# Shared SSH Key Deployment with Hiera eyaml and node\_encrypt

Dec 4, 2026 · @Sujan

## Overview

One shared RSA key pair for the `appprod` user goes to 1,500 hosts: the private key as `~appprod/.ssh/id_rsa` and the public key as `~appprod/.ssh/id_rsa.pub`. No other host receives either file. The private key stays encrypted at every stage except in the Puppet server's memory during compilation and in the final file on each host. The public key is not secret and is stored as plain text.

| Host group | Hosts | Certname pattern |
| --- | --- | --- |
| Group A | 1,200 | `PATTERN_A` |
| Group B | 200 | `PATTERN_B` |
| Group C | 100 | `PATTERN_C` |

How the key flows:

1. **Encrypt.** An admin encrypts the key with the eyaml public key and commits the ciphertext to the control repo.
2. **Compile.** For each agent run, Puppet server decrypts the value with the eyaml private key, in memory only.
3. **Re-encrypt.** The `node_encrypt::secret` function re-encrypts the value with that host's own Puppet certificate.
4. **Deliver.** The catalog carries only that per-host ciphertext, so PuppetDB, reports and the agent's cached catalog never see plaintext.
5. **Decrypt on the host.** The agent decrypts it with its own private key during the run and writes the file with mode `0600`.

Where the key is encrypted:

| Location | Private key `id_rsa` | Public key `id_rsa.pub` |
| --- | --- | --- |
| Git / control repo | Encrypted (eyaml PKCS7) | Plain text |
| Puppet server disk and backups | Encrypted (eyaml) | Plain text |
| Catalog, cached catalog, PuppetDB, reports | Encrypted per host (node\_encrypt) | Plain text |
| Puppet server memory during compile | Plaintext, briefly | Plain text |
| `~appprod/.ssh/` on each of the 1,500 hosts | Plaintext, mode 0600 | Plain text, mode 0644 |

## Prerequisites

You need the following before starting:

- **Puppet versions.** Puppet 6 or later on agents and servers, because `node_encrypt` relies on Deferred functions. Puppet 8 or 9 is assumed here.
- **Root access** on the Puppet CA/primary server and all compile servers.
- **r10k or Code Manager** deploying the control repo, with a `Puppetfile`.
- **PuppetDB** with the `puppet query` CLI, used for testing and verification.
- **Admin workstation** with the eyaml public key only, for encrypting values.

Gather these inputs:

- [ ] The three certname regexes (A, B, C)
- [ ] Confirmation that the `appprod` user and its home directory exist on all 1,500 hosts
- [ ] The `appprod` home directory path, if it is not `/home/appprod`

## Step 1: Install hiera-eyaml and node\_encrypt

**1.1 Install the eyaml gem into Puppet server** on the primary and every compile server. Puppet Enterprise already bundles it, so skip this step there.

```bash
puppetserver gem install hiera-eyaml
systemctl restart puppetserver
```

**1.2 Install the eyaml CLI** on the machine where you will encrypt values:

```bash
/opt/puppetlabs/puppet/bin/gem install hiera-eyaml
```

**1.3 Add node\_encrypt to the `Puppetfile`** in the control repo. Use `puppetlabs-node_encrypt`; the older `binford2k-node_encrypt` is deprecated.

```ruby
mod 'puppetlabs-node_encrypt'
```

Deploy the environment, for example with `r10k deploy environment production -m`. Pin the module to a version once you have tested it.

## Step 2: Check the existing eyaml keys

The eyaml keys already exist in `/etc/puppetlabs/puppet/eyaml/` and the control repo already uses them. **Do not run `eyaml createkeys` again:** new keys would make every existing `ENC[...]` value in the repo unreadable.

**2.1 Confirm the keys are on every Puppet server** (primary and all compile servers), with the same checksum everywhere:

```bash
sha256sum /etc/puppetlabs/puppet/eyaml/*.pem
```

**2.2 Confirm permissions** so only Puppet server can read the private key:

```bash
ls -l /etc/puppetlabs/puppet/eyaml/
# private_key.pkcs7.pem should be owned by puppet and mode 0400 (or 0600)
```

Fix them if needed:

```bash
chown -R puppet:puppet /etc/puppetlabs/puppet/eyaml
chmod 0500 /etc/puppetlabs/puppet/eyaml
chmod 0400 /etc/puppetlabs/puppet/eyaml/private_key.pkcs7.pem
```

**2.3 Check the backup of the private key.** A copy should be in your password manager or vault, and `/etc/puppetlabs/puppet/eyaml/` should be excluded from normal server backups and snapshots.

**2.4 Get the public key** onto the admin host where you encrypt values (`public_key.pkcs7.pem`). It can only encrypt, never decrypt.

## Step 3: Hiera configuration

The existing `hiera.yaml` needs no change. The key pairs go in the **Common secrets** level, `data/common.eyaml`, which every host reads. The `allowed_hosts` match in the class decides which hosts actually get each key.

| Hiera level | File | Used for |
| --- | --- | --- |
| Per-node secrets | `data/nodes/<certname>.eyaml` | Not used |
| Per-role secrets | `data/roles/<node_role>.eyaml` | Not used (see the warning below) |
| Common secrets | `data/common.eyaml` | `ftc_userkeys::users` |
| Common | `data/common.yaml` | `lookup_options` for `ftc_userkeys::users` |

**Don't use the Per-role secrets level for these keys.** That level is selected by `facts.node_role`, and facts are reported by the agent itself. A compromised host could set its own `node_role` fact and receive another role's secrets. The `allowed_hosts` check uses `$trusted['certname']`, which comes from the signed certificate and can't be faked.

**Why `common.eyaml` is safe for these keys.** "Common" means every host's catalog compile reads the file, not that every host receives its contents:

- **Hosts never read Hiera.** Only the Puppet server reads and decrypts `common.eyaml`, in memory, during compilation.
- **Only matching hosts get a key.** A pair enters a host's catalog only when its certname matches `allowed_hosts`. For every other host the decrypted value is discarded and never sent.
- **The match can't be faked.** It uses `$trusted['certname']` from the signed certificate.
- **What is sent stays encrypted.** Matching hosts receive the private key encrypted for that host only (node\_encrypt), so one host's catalog or cache is useless on another.

What the security actually depends on is accurate `allowed_hosts` regexes (Step 7), review of who can deploy code to the control repo, and protection of the eyaml private key. Per-node `.eyaml` files would add 1,500 copies of the same ciphertext with no gain, because the Puppet server decrypts them the same way.

Optional cleanup: the `&eyaml_options` anchor is defined twice, in Per-node secrets and Per-role secrets. YAML accepts this, but the second one can simply be `options: *eyaml_options`.

In `data/common.yaml`, make the key pair hash `Sensitive` on lookup, so it is redacted in logs and errors:

```yaml
lookup_options:
  ftc_userkeys::users:
    convert_to: Sensitive
    merge: hash
```

`merge: hash` lets you define pairs at several Hiera levels without one level replacing the others.

## Step 4: Generate the SSH key and encrypt it into Hiera

**4.1 Generate a 4096-bit RSA key** on a secured admin host that has the eyaml public key:

```bash
umask 077
ssh-keygen -t rsa -b 4096 -N '' -C appprod -f id_rsa
```

**4.2 Encrypt the private key** as a single-line string. Using `-f` reads the file as-is, which keeps the trailing newline SSH needs.

```bash
eyaml encrypt --pkcs7-public-key=public_key.pkcs7.pem -o string -f id_rsa
```

**4.3 Add the `appprod` entry** to `data/common.eyaml`. Paste the `ENC[...]` output as `private_key`, and the single line of `id_rsa.pub` as `public_key`. The public key is not secret, so it stays plain text in the same entry.

```yaml
ftc_userkeys::users:
  appprod:
    home_dir: /home/appprod
    group: production          # only if appprod's primary group is not 'appprod'
    # key_name: id_rsa         # optional, this is the default
    allowed_hosts:
      - '^PATTERN_A$'          # 1,200 hosts
      - '^PATTERN_B$'          # 200 hosts
      - '^PATTERN_C$'          # 100 hosts
    public_key: 'ssh-rsa AAAAB3NzaC1yc2E... appprod'
    private_key: ENC[PKCS7,MIIH...]
```

The entry's name is the username, so each user has one key pair.

In these YAML strings, regexes take single backslashes, for example `'^app\d{4}\.example\.com$'`. Use single quotes so YAML leaves backslashes alone.

**4.4 Verify the value decrypts** on the Puppet server before committing. Run this for one allowed host:

```bash
puppet lookup ftc_userkeys::users \
  --node app0001.example.com --environment production --explain | head
```

The output should show the eyaml level and a `Sensitive` value, not an error.

**4.5 Commit and push** `common.eyaml`. Then store `id_rsa` and `id_rsa.pub` in your password manager and delete the local plaintext:

```bash
shred -u id_rsa
```

## Step 5: Write the ftc\_userkeys module

`ftc_userkeys` follows the same pattern as `ftc_icewm::user_config`: a defined type whose title is the username, plus a class that reads every user's key pair from Hiera. A host gets only the pairs whose `allowed_hosts` match its certname. Adding a user later is a data change only.

Put the module next to `ftc_sshkey`, in the same modules directory.

**5.1 Defined type** in `ftc_userkeys/manifests/user_config.pp`:

```puppet
# ==========================================================================
# Deploys an SSH key pair (~/.ssh/id_rsa and/or id_rsa.pub) on a per-user basis.
# These are keys a user connects OUT with. For keys that allow logging IN,
# see ftc_sshkey.
#
# Parameters:
# -----------
# [*home_dir*]     - Absolute path of the user's home directory. Required.
# [*private_key*]  - Private key, Sensitive. Optional. Encrypted per host in the catalog.
# [*public_key*]   - Single-line public key (ssh-rsa AAAA... comment). Optional.
# [*group*]        - Primary group ownership. Defaults to title.
# [*key_name*]     - Key file name. Defaults to 'id_rsa'.
#
# At least one of private_key or public_key must be set.
#
define ftc_userkeys::user_config (
  String                      $home_dir,
  Optional[Sensitive[String]] $private_key = undef,
  Optional[String]            $public_key  = undef,
  String                      $group       = $title,
  String                      $key_name    = 'id_rsa',
) {

  if $private_key =~ Undef and $public_key =~ Undef {
    fail("ftc_userkeys::user_config[${title}]: set private_key, public_key or both")
  }

  $ssh_dir = "${home_dir}/.ssh"

  # Provision .ssh directory
  if !defined(File[$ssh_dir]) {
    file { $ssh_dir:
      ensure => directory,
      owner  => $title,
      group  => $group,
      mode   => '0700',
    }
  }

  # Private key: encrypted for this host only, decrypted by the agent
  if $private_key =~ NotUndef {
    file { "${ssh_dir}/${key_name}":
      ensure    => file,
      owner     => $title,
      group     => $group,
      mode      => '0600',
      backup    => false,
      show_diff => false,
      content   => $private_key.unwrap.node_encrypt::secret,
      require   => File[$ssh_dir],
    }
  }

  # Public key: not secret
  if $public_key =~ NotUndef {
    file { "${ssh_dir}/${key_name}.pub":
      ensure  => file,
      owner   => $title,
      group   => $group,
      mode    => '0644',
      content => "${public_key}\n",
      require => File[$ssh_dir],
    }
  }
}
```

**5.2 Class** in `ftc_userkeys/manifests/init.pp`:

```puppet
# Reads user key pairs from Hiera and deploys those allowed on this host.
# $trusted['certname'] comes from the host's certificate and cannot be faked.
class ftc_userkeys (
  Sensitive[Hash] $users = Sensitive({}),
) {
  $users.unwrap.each |String $user, Hash $cfg| {
    if $cfg['allowed_hosts'].any |$re| { $trusted['certname'] =~ $re } {
      ftc_userkeys::user_config { $user:
        home_dir    => $cfg['home_dir'],
        group       => pick($cfg['group'], $user),
        key_name    => pick($cfg['key_name'], 'id_rsa'),
        private_key => $cfg['private_key'] ? {
          undef   => undef,
          default => Sensitive($cfg['private_key']),
        },
        public_key  => $cfg['public_key'],
      }
    }
  }
}
```

Each entry can carry both keys, only `private_key`, or only `public_key`:

| Hiera entry has | Result on matching hosts |
| --- | --- |
| Both keys | `id_rsa` and `id_rsa.pub` |
| Only `private_key` | `id_rsa` only |
| Only `public_key` | `id_rsa.pub` only; no eyaml needed for that entry |
| Neither | Compile fails with an error naming the user |

Dropping a key from an existing entry stops Puppet managing that file but does not delete it from the hosts.

What each part does:

- **`allowed_hosts` matching.** Controls access. A user whose patterns don't match the host's certname never enters that host's catalog, so other hosts get nothing.
- **`.node_encrypt::secret`.** Encrypts the private key on the server with this host's certificate and adds a Deferred decrypt that runs on the agent. The catalog holds only ciphertext.
- **`backup => false` and `show_diff => false`.** Keep old private keys out of the clientbucket, and keep content out of agent output and reports.
- **`!defined(File[$ssh_dir])`.** Same guard as `ftc_icewm`: if another module already manages `~/.ssh`, this one doesn't redeclare it. Search the control repo for `appprod/.ssh` before rollout.
- **`pick()`.** Comes from `puppetlabs-stdlib`; add it to the `Puppetfile` if it is not there.
- **Users must exist.** Each user must already exist on the matching hosts, or the `file` resources fail.

**5.3 Include the class.** Add `include ftc_userkeys` to the roles of the 1,500 hosts, or to every host. Including it widely is safe because the `allowed_hosts` match decides who gets each key.

## Step 6: Make encryption work on compile servers

`node_encrypt` needs each host's public certificate on whichever server compiles its catalog. Current module versions get it from the host's `clientcert_pem` fact, so this usually works with no extra setup.

If compiles fail on compile servers with a certificate-not-found error, classify **every** Puppet server, including the CA, with the certificate sync class:

```puppet
class role::puppetserver {
  include node_encrypt::certificates
}
```

The class creates a file server mount on the CA and copies all agent public certificates to `$ssldir/certs` on each compile server. It adds its own `auth.conf` rule with sort order 300. Set its `sort_order` parameter if you have customised `auth.conf`.

Test on a single-server setup first:

```bash
puppet node encrypt -t app0001.example.com "test"
```

The command should print a `-----BEGIN PKCS7-----` block.

## Step 7: Test the certname patterns

Check the three patterns against the real certnames in PuppetDB before any host gets the class. Each count must match, and the total must be 1,500.

```bash
puppet query 'nodes[certname]{}' | jq -r '.[].certname' > certs.txt

grep -cE '^PATTERN_A$' certs.txt   # expect 1200
grep -cE '^PATTERN_B$' certs.txt   # expect 200
grep -cE '^PATTERN_C$' certs.txt   # expect 100
grep -E  '^(PATTERN_A|PATTERN_B|PATTERN_C)$' certs.txt | wc -l   # expect 1500
```

List the hosts that match no pattern with `grep -vE`. Confirm none of them should have the key.

Regex rules:

- **Anchors.** Always use `^` and `$`.
- **Dots.** Escape them as `\.`.
- **Backslashes.** Use single backslashes in both grep and Puppet regex literals (`/.../`).

## Step 8: Roll out and verify

Roll out in batches so a mistake affects a few hosts, not 1,500.

1. **Canary: 3 hosts per group (9 total).** Run `puppet agent -t` on each, then check:
   - `stat -c '%a %U %n' ~appprod/.ssh/id_rsa ~appprod/.ssh/id_rsa.pub` shows `600 appprod` and `644 appprod`
   - `sudo -u appprod ssh-keygen -y -f ~appprod/.ssh/id_rsa` prints the same key as `id_rsa.pub`, which proves the pair matches
2. **Check the catalog is encrypted.** On a canary, confirm the cached catalog holds no plaintext private key:
   - `grep -c 'BEGIN OPENSSH\|BEGIN RSA' /opt/puppetlabs/puppet/cache/client_data/catalog/$(puppet config print certname).json` returns `0`
3. **Negative test.** On one host that includes the class but matches no pattern, run `puppet agent -t`. The run must succeed and create neither file.
4. **Group C (100 hosts).** Review Puppet reports for failures before continuing.
5. **Group B (200 hosts).**
6. **Group A (1,200 hosts).** Let the normal agent run interval spread the load.
7. **Confirm coverage** in PuppetDB: both files should be reported by exactly 1,500 hosts.

```bash
puppet query 'resources[certname]{ type = "File" and title = "/home/appprod/.ssh/id_rsa" }' | jq length       # expect 1500
puppet query 'resources[certname]{ type = "File" and title = "/home/appprod/.ssh/id_rsa.pub" }' | jq length   # expect 1500
```

## Adding another user

A new user needs a Hiera entry and no code change:

1. **Generate a key pair** for the user (Step 4.1, with `-C <user>`).
2. **Encrypt the private key** (Step 4.2).
3. **Add an entry** under `ftc_userkeys::users`, named after the user, with `home_dir`, `allowed_hosts`, `public_key` and `private_key`. Add `group` or `key_name` only if they differ from the defaults.
4. **Test the new `allowed_hosts` patterns** against PuppetDB (Step 7). A loose regex silently gives the key to extra hosts.
5. **Confirm the user exists** on every matching host, and that those hosts include `ftc_userkeys`.
6. **Roll out** with a canary first (Step 8).

Example entry:

```yaml
  appbatch:
    home_dir: /opt/appbatch
    allowed_hosts:
      - '^batch\d{2}\.example\.com$'
    public_key: 'ssh-rsa AAAA... appbatch'
    private_key: ENC[PKCS7,MIIH...]
```

To remove a user's keys, delete the entry, then remove the files from the hosts. Removing an entry stops Puppet managing the files but does not delete them.

## Key rotation

Rotation needs one commit and no host-side work. Rotate on a fixed schedule, and immediately when a host is compromised or someone with root access leaves.

1. **Generate a new key pair** (Step 4.1).
2. **If the key is trusted anywhere else,** for example in an `authorized_keys` file that other teams manage, add the new public key there first, next to the old one.
3. **Update Hiera.** In the user's entry in `data/common.eyaml`, replace `private_key` with the new encrypted value (Step 4.2) and `public_key` with the new public key, in one commit. Deploy it. All matching hosts get the new pair within one agent run interval.
4. **Verify.** Confirm both files changed on all hosts, using Puppet reports or a PuppetDB events query.
5. **Remove the old public key** from wherever it was trusted.

To rotate the eyaml keys themselves:

1. **Generate a new eyaml key pair.**
2. **Re-encrypt every value** in the repo with it, using `eyaml recrypt` per file.
3. **Swap the keys** on all Puppet servers in the same change window.

## Security limits and troubleshooting

Remaining risks, by design:

- **Root on any of the 1,500 hosts** can read the private key. Keep the `appprod` account unprivileged, and limit wherever the key is trusted (for example `from=` and `command=` in `authorized_keys`).
- **Root on a Puppet server** holds the eyaml private key and can decrypt it.
- **Anyone who can deploy Puppet code** could write code that exposes the key on a host. Require reviewed pull requests for the control repo.

Troubleshooting:

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Lookup of key ... failed` / decrypt error | eyaml private key missing or unreadable on that compile server | Check path and `puppet` ownership (Step 2.3) |
| `Unknown function node_encrypt::secret` or `pick` | Module not deployed to the environment | Add `puppetlabs-node_encrypt` and `puppetlabs-stdlib` to the `Puppetfile` and redeploy |
| Certificate not found when compiling | Compile server lacks the host's public cert | Classify servers with `node_encrypt::certificates` (Step 6) |
| Agent fails decrypting the Deferred value | Host's certificate was regenerated after compile, or catalog is stale | Rerun `puppet agent -t` |
| Host gets no key files | Certname matches no `allowed_hosts` pattern, or the host doesn't include the class | Intended for unlisted hosts; otherwise fix the regex (Step 7) or the role |
| `Could not find user appprod` | User missing on that host | Create the user before applying |
| SSH `Load key: invalid format` | Missing trailing newline in the encrypted value | Re-encrypt with `-f` (Step 4.2) |

Open items:

- [ ] Replace `PATTERN_A`, `PATTERN_B`, `PATTERN_C` in the `appprod` entry with the real regexes and confirm counts (Step 7)
- [ ] Confirm `appprod` exists on all 1,500 hosts and its home directory path (Step 4.3)
- [ ] Confirm `puppetlabs-stdlib` is in the `Puppetfile`
- [ ] Test the `node_encrypt::secret` syntax against the pinned module version in a dev environment
- [ ] Agree on a rotation interval and owner

Sources:

- [puppetlabs-node\_encrypt (GitHub)](https://github.com/puppetlabs/puppetlabs-node_encrypt)
- [Configuring a hierarchy level: hiera-eyaml (Puppet docs)](https://help.puppet.com/core/current/Content/PuppetCore/hiera_eyaml.htm)
- [hiera-eyaml (Vox Pupuli)](https://github.com/voxpupuli/hiera-eyaml)

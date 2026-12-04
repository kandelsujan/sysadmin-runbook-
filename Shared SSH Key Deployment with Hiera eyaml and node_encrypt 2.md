# Shared SSH Key Deployment with Hiera eyaml and node\_encrypt

Dec 4, 2026 · @Sujan

## Overview

One shared RSA key is deployed as `/home/deploy/.ssh/id_rsa` to 1,500 hosts. The key stays encrypted at every stage except in the Puppet server's memory during compilation and in the final file on each host.

The private key and its public key go to different hosts:

| Key | Goes to | Managed by |
| --- | --- | --- |
| Private key (`id_rsa`) of the application user | The 1,500 selected hosts only | `profile::shared_ssh_key` (Steps 1–7) |
| Public key (`id_rsa.pub`) | Only the destination hosts the application user logs in to | `ftc_sshkey`, Hiera data set only for those hosts (Step 8) |

No other host receives either key.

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

| Location | State |
| --- | --- |
| Git / control repo | Encrypted (eyaml PKCS7) |
| Puppet server disk and backups | Encrypted (eyaml) |
| Catalog, cached catalog, PuppetDB, reports | Encrypted per host (node\_encrypt) |
| Puppet server memory during compile | Plaintext, briefly |
| `/home/deploy/.ssh/id_rsa` on each host | Plaintext, mode 0600 |

## Prerequisites

You need the following before starting:

- **Puppet versions.** Puppet 6 or later on agents and servers, because `node_encrypt` relies on Deferred functions. Puppet 8 or 9 is assumed here.
- **Root access** on the Puppet CA/primary server and all compile servers.
- **r10k or Code Manager** deploying the control repo, with a `Puppetfile`.
- **PuppetDB** with the `puppet query` CLI, used for testing and verification.
- **Admin workstation** with the eyaml public key only, for encrypting values.

Gather these inputs:

- [ ] The three certname regexes (A, B, C)
- [ ] The target server(s) the key logs into, and the account used there
- [ ] The command the key is allowed to run on the target (for `command=`)
- [ ] The source network ranges of the 1,500 hosts (for `from=`)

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

## Step 2: Create and protect the eyaml keys

**2.1 Generate the key pair** on the primary Puppet server:

```bash
mkdir -p /etc/puppetlabs/puppet/eyaml
cd /etc/puppetlabs/puppet/eyaml
eyaml createkeys \
  --pkcs7-private-key=private_key.pkcs7.pem \
  --pkcs7-public-key=public_key.pkcs7.pem
```

**2.2 Lock down permissions** so only Puppet server can read the private key:

```bash
chown -R puppet:puppet /etc/puppetlabs/puppet/eyaml
chmod 0500 /etc/puppetlabs/puppet/eyaml
chmod 0400 /etc/puppetlabs/puppet/eyaml/private_key.pkcs7.pem
chmod 0444 /etc/puppetlabs/puppet/eyaml/public_key.pkcs7.pem
```

**2.3 Copy both keys to every compile server**, to the same path with the same permissions. Use scp or rsync over SSH, never Git.

**2.4 Protect backups:**

- **Offline backup.** Store a copy of `private_key.pkcs7.pem` in your password manager or vault. Losing it means every eyaml value in the repo is unreadable.
- **Exclude from server backups.** Exclude `/etc/puppetlabs/puppet/eyaml/` from normal server backups and snapshots, so a stolen backup contains only ciphertext.

**2.5 Distribute the public key** to admins who encrypt values. Anyone can encrypt with it, but no one can decrypt with it.

## Step 3: Configure Hiera

In the control repo's `hiera.yaml`, add an eyaml level ahead of your normal YAML levels:

```yaml
---
version: 5
defaults:
  datadir: data
  data_hash: yaml_data

hierarchy:
  - name: "Secrets (eyaml)"
    lookup_key: eyaml_lookup_key
    paths:
      - "secrets/nodes/%{trusted.certname}.eyaml"
      - "secrets/common.eyaml"
    options:
      pkcs7_private_key: /etc/puppetlabs/puppet/eyaml/private_key.pkcs7.pem
      pkcs7_public_key:  /etc/puppetlabs/puppet/eyaml/public_key.pkcs7.pem

  - name: "Per-node data"
    path: "nodes/%{trusted.certname}.yaml"

  - name: "Common data"
    path: "common.yaml"
```

In `data/common.yaml`, make the key `Sensitive` on lookup, so it is redacted in logs and errors:

```yaml
lookup_options:
  profile::shared_ssh_key::private_key:
    convert_to: Sensitive
```

## Step 4: Generate the SSH key and encrypt it into Hiera

**4.1 Generate a 4096-bit RSA key** on a secured admin host that has the eyaml public key:

```bash
umask 077
ssh-keygen -t rsa -b 4096 -N '' -C shared-deploy -f id_rsa
```

**4.2 Encrypt it into eyaml block format.** Using `-f` reads the file as-is, which keeps the trailing newline SSH needs.

```bash
eyaml encrypt \
  --pkcs7-public-key=public_key.pkcs7.pem \
  --label 'profile::shared_ssh_key::private_key' \
  --output block \
  -f id_rsa
```

**4.3 Paste the output into `data/secrets/common.eyaml`:**

```yaml
---
profile::shared_ssh_key::private_key: >
  ENC[PKCS7,MIIH...long block...]
```

**4.4 Verify the value decrypts** on the Puppet server before committing. Run this for one allowed host:

```bash
puppet lookup profile::shared_ssh_key::private_key \
  --node app0001.example.com --environment production --explain | head
```

The output should show the eyaml level and a `Sensitive` value, not an error.

**4.5 Commit and push** `common.eyaml`. Then store `id_rsa` and `id_rsa.pub` in your password manager and delete the local plaintext:

```bash
shred -u id_rsa
```

Keep `id_rsa.pub`; you need it for the target servers in Step 8.

## Step 5: Write the profile class

Create `site-modules/profile/manifests/shared_ssh_key.pp`:

```puppet
# Deploys the shared deploy SSH key, encrypted per host in the catalog.
class profile::shared_ssh_key (
  Sensitive[String] $private_key,
  String            $user = 'deploy',
) {
  # Only these certnames may receive the key. $trusted cannot be faked by the agent.
  $allowed = [
    /^PATTERN_A$/,   # 1,200 hosts
    /^PATTERN_B$/,   # 200 hosts
    /^PATTERN_C$/,   # 100 hosts
  ]

  unless $allowed.any |$re| { $trusted['certname'] =~ $re } {
    fail("${trusted['certname']} is not allowed the shared SSH key")
  }

  file { "/home/${user}/.ssh":
    ensure => directory,
    owner  => $user,
    group  => $user,
    mode   => '0700',
  }

  file { "/home/${user}/.ssh/id_rsa":
    ensure    => file,
    owner     => $user,
    group     => $user,
    mode      => '0600',
    backup    => false,
    show_diff => false,
    content   => $private_key.unwrap.node_encrypt::secret,
    require   => File["/home/${user}/.ssh"],
  }
}
```

What each part does:

- **`$trusted['certname']` allowlist.** Replaces `auth.conf` as the access control, and the class fails to compile for any host outside the three patterns. Puppet regexes need single backslashes, for example `/^app\d{4}\.example\.com$/`.
- **`.node_encrypt::secret`.** Encrypts the value on the server with this host's certificate and adds a Deferred decrypt that runs on the agent. The catalog holds only ciphertext.
- **`backup => false`.** Stops the agent from keeping old keys in its clientbucket.
- **`show_diff => false`.** Keeps content out of agent output and reports.

Assign the class to the 1,500 hosts through your existing roles, for example `include profile::shared_ssh_key` in the relevant role classes. The allowlist is a safety net, not the classification.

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

## Step 8: Authorize the key on target servers with ftc\_sshkey

The private key on the 1,500 hosts only works if its public key (`id_rsa.pub`) is in `authorized_keys` on the destination host(s) the application user logs in to. The existing `ftc_sshkey` module does this. It only adds keys on hosts whose Hiera data contains the entry, so the Hiera file you choose decides where the public key goes.

| The application user connects to | Put the `ftc_sshkey` entry in |
| --- | --- |
| A few central servers (git, file or app server) | Those servers' node or role Hiera files only |
| The 1,500 hosts themselves (host to host) | The Hiera level that covers exactly those 1,500 hosts |
| Systems not managed by this Puppet | Nowhere; their owners add the public key |

`ftc_sshkey` passes every Hiera field to `ssh_authorized_key`, so the `options` restrictions work without code changes.

**8.1 Add the key to the destination hosts' Hiera data**, for example `data/nodes/target01.example.com.yaml`. Never put it in `common.yaml`, which would authorize the key on every host.

```yaml
ftc_sshkey::keys:
  shared-deploy:
    ensure: present
    user: svc_account
    type: ssh-rsa
    key: AAAAB3NzaC1yc2E...   # base64 part only, no 'ssh-rsa' prefix or comment
    options:
      - 'from="10.20.0.0/16"'
      - 'restrict'
      - 'command="/usr/local/bin/allowed-task"'
```

| Option | Effect |
| --- | --- |
| `from=` | Key only works from the hosts' network ranges (comma-separate several CIDRs) |
| `restrict` | Disables port, agent and X11 forwarding and the PTY |
| `command=` | Key can only run this one command, never a shell |

**8.2 Watch for purging.** The module sets `purge_ssh_keys => true` on each user it manages, so every key for `svc_account` that is not in Hiera is removed.

- **Collect existing keys first.** Add any keys already in `svc_account`'s `authorized_keys` to Hiera before the first run, or they are deleted.
- **Merge Hiera levels.** If `ftc_sshkey::keys` is set at several levels, set a hash merge so a lower level doesn't silently replace (and purge) the others:

```yaml
lookup_options:
  ftc_sshkey::keys:
    merge: hash
```

**8.3 Harden the target servers:**

- **Unprivileged account.** `svc_account` has no sudo rights.
- **Verbose logging.** Set `LogLevel VERBOSE` in `sshd_config` so each login logs the key fingerprint.
- **RSA signatures.** OpenSSH 8.8 and later reject SHA-1 `ssh-rsa` signatures. RSA keys still work through rsa-sha2-256/512 when both ends are current.

Purging makes rotation clean: add the new key as a second entry, and when all hosts have the new private key, delete the old entry from Hiera. The next run removes it from `authorized_keys`.

## Step 9: Roll out and verify

Roll out in batches so a mistake affects a few hosts, not 1,500.

1. **Target servers first.** Put the restricted public key in place (Step 8) before any host has the private key.
2. **Canary: 3 hosts per group (9 total).** Run `puppet agent -t` on each, then check:
   - `stat -c '%a %U' /home/deploy/.ssh/id_rsa` shows `600 deploy`
   - `sudo -u deploy ssh -i /home/deploy/.ssh/id_rsa target-server` runs the allowed command
3. **Check the catalog is encrypted.** On a canary, confirm the cached catalog holds no plaintext key:
   - `grep -c 'BEGIN OPENSSH\|BEGIN RSA' /opt/puppetlabs/puppet/cache/client_data/catalog/$(puppet config print certname).json` returns `0`
4. **Negative test.** Add the class to one host outside the patterns. Its agent run must fail with "is not allowed the shared SSH key". Then remove the class.
5. **Group C (100 hosts).** Review Puppet reports for failures before continuing.
6. **Group B (200 hosts).**
7. **Group A (1,200 hosts).** Let the normal agent run interval spread the load.
8. **Confirm coverage** in PuppetDB:

```bash
puppet query 'resources[certname]{ type = "File" and title = "/home/deploy/.ssh/id_rsa" }' | jq length   # expect 1500
```

## Key rotation

Rotation needs one commit and no host-side work. Rotate on a fixed schedule, and immediately when a host is compromised or someone with root access leaves.

1. **Generate a new key** (Step 4.1).
2. **Add the new public key** to `authorized_keys` on all target servers, next to the old one, with the same restrictions.
3. **Re-encrypt into Hiera.** Encrypt the new private key (Step 4.2), replace the value in `data/secrets/common.eyaml`, commit and deploy. All 1,500 hosts get the new key within one agent run interval.
4. **Verify.** Confirm the `id_rsa` resource changed on all hosts, using Puppet reports or a PuppetDB events query.
5. **Remove the old public key** from `authorized_keys`.

To rotate the eyaml keys themselves:

1. **Generate a new eyaml key pair.**
2. **Re-encrypt every value** in the repo with it, using `eyaml recrypt` per file.
3. **Swap the keys** on all Puppet servers in the same change window.

## Security limits and troubleshooting

Remaining risks, by design:

- **Root on any of the 1,500 hosts** can read the key. Step 8 restrictions limit the damage.
- **Root on a Puppet server** holds the eyaml private key and can decrypt it.
- **Anyone who can deploy Puppet code** could write code that exposes the key on a host. Require reviewed pull requests for the control repo.

Troubleshooting:

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Lookup of key ... failed` / decrypt error | eyaml private key missing or unreadable on that compile server | Check path and `puppet` ownership (Step 2.3) |
| `Unknown function node_encrypt::secret` | Module not deployed to the environment | Check the `Puppetfile` and redeploy (Step 1.3) |
| Certificate not found when compiling | Compile server lacks the host's public cert | Classify servers with `node_encrypt::certificates` (Step 6) |
| Agent fails decrypting the Deferred value | Host's certificate was regenerated after compile, or catalog is stale | Rerun `puppet agent -t` |
| `is not allowed the shared SSH key` | Certname matches no pattern | Intended for unlisted hosts; otherwise fix the regex (Step 7) |
| SSH `Load key: invalid format` | Missing trailing newline in the encrypted value | Re-encrypt with `-f` (Step 4.2) |

Open items:

- [ ] Replace `PATTERN_A`, `PATTERN_B`, `PATTERN_C` with the real regexes and confirm counts (Step 7)
- [ ] Confirm target account, `command=` and `from=` ranges (Step 8)
- [ ] Test the `node_encrypt::secret` syntax against the pinned module version in a dev environment
- [ ] Agree on a rotation interval and owner

Sources:

- [puppetlabs-node\_encrypt (GitHub)](https://github.com/puppetlabs/puppetlabs-node_encrypt)
- [Configuring a hierarchy level: hiera-eyaml (Puppet docs)](https://help.puppet.com/core/current/Content/PuppetCore/hiera_eyaml.htm)
- [hiera-eyaml (Vox Pupuli)](https://github.com/voxpupuli/hiera-eyaml)

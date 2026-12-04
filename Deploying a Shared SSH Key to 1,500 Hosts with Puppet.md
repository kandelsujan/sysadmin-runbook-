# Deploying a Shared SSH Key to 1,500 Hosts with Puppet

Dec 4, 2026 · @Sujan

## Overview

One shared RSA private key is deployed as `~/.ssh/id_rsa` for the `deploy` user on 1,500 hosts. Puppet serves it from a private file server mount, and `auth.conf` limits access by certname.

| Host group | Hosts | Certname pattern |
| --- | --- | --- |
| Group A | 1,200 | `PATTERN_A` |
| Group B | 200 | `PATTERN_B` |
| Group C | 100 | `PATTERN_C` |
| **Total** | **1,500** |  |

We chose the file server approach over Hiera eyaml for three reasons:

- **Not in Git.** The key never enters the control repo, so people with repo access cannot read or decrypt it.
- **Not in the catalog.** Catalogs carry only a URL and a checksum, so the key stays out of catalog caches, PuppetDB and reports.
- **No extra infrastructure.** It needs no Vault, SSH CA or eyaml key management.

Our certificates carry no `pp_role` extension, so access is controlled by certname patterns.

## Security model

The key is safe from people who only have Git access and from unlisted hosts. Root on any one of the 1,500 hosts can copy it, so we assume it will leak eventually. The target-side restrictions are what keep a leaked copy harmless.

| Who | Can read the key? | Why |
| --- | --- | --- |
| Root on any of the 1,500 hosts | Yes | The file is on disk; root reads any file |
| `deploy` user on those hosts | Yes | Owns the file (intended) |
| Root or `puppet` user on Puppet servers | Yes | Stored in plaintext in the mount directory |
| Anyone who can deploy Puppet code | Indirectly | Could write code that copies the file on a node they control |
| Hosts not matching the three patterns | No | `auth.conf` returns 403 |
| People with only repo access | No | Key is not in Git |
| PuppetDB, reports, logs | No | Only the URL and checksum are recorded |

Consequences of using one shared key:

- **One compromise exposes every host.** A single compromised host exposes the key for all 1,500.
- **Revocation means rotation.** You cannot revoke one host's key; you rotate the key for everyone.
- **Limit the damage.** Restrict the key on the target side (`from=`, `restrict`, `command=`), use an unprivileged account, and rotate regularly.

## Step 1: Generate the key

Generate a 4096-bit RSA key on a secured admin host, not on a node:

```bash
ssh-keygen -t rsa -b 4096 -N '' -C shared-deploy -f id_rsa
```

This produces `id_rsa` (private) and `id_rsa.pub` (public). Keep a backup of both in your password manager or secrets vault. Delete the copies on the admin host once they are on the Puppet server(s).

## Step 2: Set up the file server mount

On every Puppet server (primary and all compile servers), create the mount directory and place the key there:

```bash
mkdir -p /etc/puppetlabs/puppet/shared
install -o puppet -g puppet -m 0600 id_rsa /etc/puppetlabs/puppet/shared/id_rsa
chown puppet:puppet /etc/puppetlabs/puppet/shared
chmod 0700 /etc/puppetlabs/puppet/shared
```

Add the mount to `/etc/puppetlabs/puppet/fileserver.conf`:

```ini
[shared]
  path /etc/puppetlabs/puppet/shared
```

The directory lives outside the control repo and is never committed to Git. With several compile servers, sync the file with rsync over SSH from a secured host, not through code deployment.

## Step 3: Restrict access in auth.conf

Add this rule to `/etc/puppetlabs/puppetserver/conf.d/auth.conf` inside the `rules` array. A host whose certname matches any of the three patterns may fetch the key, and every other host gets a 403.

```hocon
{
  match-request: {
    path: "^/puppet/v3/file_(content|metadata|metadatas)/shared/"
    type: regex
  }
  allow: [
    "/^PATTERN_A$/",   # 1,200 hosts
    "/^PATTERN_B$/",   # 200 hosts
    "/^PATTERN_C$/"    # 100 hosts
  ]
  sort-order: 400
  name: "shared ssh key"
},
```

Rules for writing the patterns:

- **Sort order.** `sort-order: 400` puts this rule ahead of the default file rule (500), so it takes effect.
- **Anchors.** Always use `^` and `$`. Without them, `app\d+` also matches `evil-app1.attacker.com`.
- **Dots.** Escape them as `\.` so they match only a literal dot.
- **Double backslashes.** HOCON strings need them: `\d` is written `\\d` and `\.` is written `\\.`.
- **Certnames only.** Never base access on facts or Hiera data. A compromised host can fake its facts but not its certname.

Restart Puppet server after the change:

```bash
systemctl restart puppetserver
```

## Step 4: Test the patterns

Before deploying `auth.conf`, check the patterns against the real certnames in PuppetDB. Each count must match exactly, and the combined count must be 1,500 with no extras.

```bash
puppet query 'nodes[certname]{}' | jq -r '.[].certname' > certs.txt

grep -cE '^PATTERN_A$' certs.txt   # expect 1200
grep -cE '^PATTERN_B$' certs.txt   # expect 200
grep -cE '^PATTERN_C$' certs.txt   # expect 100
grep -E  '^(PATTERN_A|PATTERN_B|PATTERN_C)$' certs.txt | wc -l   # expect 1500
```

In `grep`, use single backslashes (`\.`, `[0-9]`); only `auth.conf` needs them doubled. To see hosts that match no pattern, add `-v` to the last `grep`. Review that list to confirm none of those hosts should have the key.

## Step 5: Puppet manifest

Create a profile class and include it on the 1,500 hosts, for example through the roles those hosts already use.

```puppet
class profile::shared_ssh_key (
  String $user = 'deploy',
) {
  file { "/home/${user}/.ssh":
    ensure => directory,
    owner  => $user,
    group  => $user,
    mode   => '0700',
  }

  file { "/home/${user}/.ssh/id_rsa":
    ensure    => file,
    source    => 'puppet:///shared/id_rsa',
    owner     => $user,
    group     => $user,
    mode      => '0600',
    backup    => false,
    show_diff => false,
    require   => File["/home/${user}/.ssh"],
  }
}
```

What the key settings do:

- **`puppet:///shared/...`** fetches from the private mount. Never use `puppet:///modules/...`, which every node can read and which lives in Git.
- **`backup => false`** stops the agent from keeping copies of replaced keys in its local clientbucket.
- **`show_diff => false`** keeps file content out of agent output and reports.

## Step 6: Restrict the key on target servers

This is the most important control: it limits what a leaked copy of the key can do. On each server the key logs into, add the public key to the target account's `authorized_keys` with restrictions:

```
from="10.20.0.0/16",restrict,command="/usr/local/bin/allowed-task" ssh-rsa AAAA... shared-deploy
```

| Option | Effect |
| --- | --- |
| `from=` | Key only works from the hosts' network ranges (comma-separate several CIDRs) |
| `restrict` | Disables port, agent and X11 forwarding and the PTY |
| `command=` | Key can only run this one command, never a shell |

Further hardening on the target servers:

- **Unprivileged account.** The target account should have no sudo rights.
- **Verbose logging.** Set `LogLevel VERBOSE` in `sshd_config` so each login records the key fingerprint used.
- **RSA signatures.** OpenSSH 8.8 and later reject SHA-1 `ssh-rsa` signatures. RSA keys still work through rsa-sha2-256/512 when both ends are current. An auth failure from a very old client usually has this cause.

## Step 7: Rollout and verification

Roll out in four batches, so a mistake in `auth.conf` or the manifest hits a few hosts and not 1,500.

1. **Target servers first.** Add the restricted public key (Step 6) before any host has the private key.
2. **Canary: 3 hosts per group (9 total).** Run `puppet agent -t` on each. Confirm the file exists with mode `0600`, owner `deploy`, and that `ssh -i ~/.ssh/id_rsa` to the target works.
3. **Negative test.** On one host outside all three patterns, apply the class. The file resource must fail with a 403 from Puppet server.
4. **Group C (100 hosts).** Check the Puppet reports for failures before continuing.
5. **Group B (200 hosts).**
6. **Group A (1,200 hosts).** Let the normal agent run interval spread the load.
7. **Confirm coverage.** Query PuppetDB for the `File[/home/deploy/.ssh/id_rsa]` resource and check that 1,500 hosts report it.

```bash
puppet query 'resources[certname]{ type = "File" and title = "/home/deploy/.ssh/id_rsa" }' | jq length   # expect 1500
```

## Key rotation

Rotate on a fixed schedule, and immediately when a host is compromised or someone with root access leaves. Rotation causes no downtime when done in this order:

1. **Generate the new key** (Step 1).
2. **Add the new public key** to `authorized_keys` on all target servers, next to the old one, with the same restrictions.
3. **Replace the private key** in `/etc/puppetlabs/puppet/shared/id_rsa` on every Puppet server. All 1,500 hosts pick it up within one agent run interval.
4. **Verify the rollout.** Check that every host has the new checksum, using the PuppetDB query from Step 7 or the reports.
5. **Remove the old public key** from `authorized_keys` on all target servers.

## Common mistakes and open items

Mistakes to avoid:

- **Using `puppet:///modules/...`.** The key ends up in Git and is readable by every node.
- **Unanchored or unescaped regexes in `auth.conf`.** They can match unintended certnames.
- **Default backup behaviour.** Forgetting `backup => false` leaves old keys in the agent clientbucket.
- **Missing compile servers.** Updating the key on only the primary server means compile servers serve the old key or fail.
- **Loosening the default `auth.conf` file rules** while debugging, and not reverting them.
- **Skipping the target-side restrictions.** Without them, a leaked key gives a full shell.

Open items:

- [ ] Replace `PATTERN_A`, `PATTERN_B` and `PATTERN_C` with the real certname regexes and confirm the counts (Step 4).
- [ ] Confirm the target account name and the exact command for `command=`.
- [ ] Confirm the source network ranges for `from=`.
- [ ] Agree on a rotation interval and an owner.
- [ ] Consider moving to SSH certificates or per-host keys later, which removes the shared-key risk.

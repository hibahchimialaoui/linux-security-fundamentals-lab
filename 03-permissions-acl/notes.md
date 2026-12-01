# Module 3: Files, permissions, ACLs and SUID review

## Goal
Control who can read, write and execute what on the Medina Logistics server: a shared folder for developers, logs readable by operators, secrets for root only, one precise exception for the auditor, then a hunt for risky files that attackers also look for.

## Tasks

| # | Task | Key command | Evidence |
|---|---|---|---|
| 1 | State before: default umask and `/srv` | `umask`, `ls -ld` | `permissions-before.png` |
| 2 | Create the 3 folders with owners and modes | `mkdir`, `chown`, `chmod` | `medina-tree.png` |
| 3 | Test setgid on `app` | `touch` as alice | `setgid-test.png` |
| 4 | Test allowed and denied access | `sudo -u ... ls/touch` | `access-tests.png` |
| 5 | Give carol read-only access with an ACL | `setfacl`, `getfacl` | `acl-carol.png` |
| 5b | Default ACL so `dev` can write new files | `setfacl -d` | `acl-dev-default.png` |
| 6 | List SUID binaries | `find / -perm -4000` | list below |
| 7 | List world-writable files and directories | `find / -perm -0002` | counts below |

## Design

| Folder | Owner:group | Mode | Meaning |
|---|---|---|---|
| `/srv/medina/app` | alice:dev | `2775` | `dev` works here, setgid makes new files inherit group `dev` |
| `/srv/medina/logs` | root:ops | `750` | `ops` reads, everyone else is denied |
| `/srv/medina/secrets` | root:root | `700` | root only |

## Commands

```bash
sudo mkdir -p /srv/medina/{app,logs,secrets}
sudo chown -R alice:dev /srv/medina/app
sudo chmod 2775 /srv/medina/app
sudo chown root:ops /srv/medina/logs
sudo chmod 750 /srv/medina/logs
sudo chown root:root /srv/medina/secrets
sudo chmod 700 /srv/medina/secrets

sudo setfacl -m u:carol:rx /srv/medina/logs
sudo setfacl -m u:carol:r /srv/medina/logs/app.log

sudo setfacl -m g:dev:rwx /srv/medina/app
sudo setfacl -d -m g:dev:rwx /srv/medina/app

sudo find / -xdev -perm -4000 -type f 2>/dev/null | sort
sudo find / -xdev -type f -perm -0002 2>/dev/null
sudo find / -xdev -type d -perm -0002 ! -perm -1000 2>/dev/null
sudo find / -xdev -type d -perm -1002 2>/dev/null
```

## Results

### Before
- `umask` is `0002` for the normal user (Ubuntu default with a private group), so new files are `664`. Root uses `0022`.
- `/srv` is `root:root 755` and `/srv/medina` did not exist.

### setgid on `app`
- Files and directories created by alice get group `dev` even though her primary group is `alice`. A new directory also inherits the setgid bit (`drwxr-sr-x`).
- Observation: the files were `-rw-r--r--`, not `-rw-rw-r--`. Under `sudo`, the umask is `0022`, so the group `dev` could read but not write. **setgid fixes the group, not the permissions.**
- Fix: a default ACL on `app` (see below).

### Access tests

| Test | Result | Why |
|---|---|---|
| bob lists `logs` | allowed | bob is in `ops` |
| bob lists `secrets` | denied | `700 root` |
| bob writes in `app` | denied | bob is not in `dev` |
| carol lists `logs` (before ACL) | denied | carol is not in `ops` |
| alice lists `logs` | denied | alice is not in `ops` |
| alice writes in `app` | allowed | owner |

### ACL for carol (auditor)
- Before: `getfacl` showed only `user::rwx`, `group::r-x`, `other::---`.
- After: `user:carol:r-x` and `mask::r-x`, and `ls -ld` shows a `+` (`drwxr-x---+`).
- carol can list `logs` and read `app.log`, but `touch` is denied. She has read-only access without being in `ops`, which has sudo rights.

### Default ACL for `dev`
- `getfacl /srv/medina/app` shows `group:dev:rwx` and `default:group:dev:rwx`.
- A new file is `-rw-rw-r--+` with `group:dev:rwx` (effective `rw-`), so the group can now write. Older files without the `+` are unchanged: a default ACL only applies to new files.

### SUID binaries (17)

```
/usr/bin/chfn
/usr/bin/chsh
/usr/bin/fusermount3
/usr/bin/gpasswd
/usr/bin/mount
/usr/bin/ntfs-3g
/usr/bin/passwd
/usr/bin/pkexec
/usr/bin/su
/usr/bin/sudo.ws
/usr/bin/umount
/usr/bin/vmware-user-suid-wrapper
/usr/lib/cargo/bin/su
/usr/lib/cargo/bin/sudo
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/lib/openssh/ssh-keysign
/usr/sbin/pppd
```

- None in `/home` or `/tmp`, and no `find`, `vim` or `python` with SUID.
- `passwd` is SUID because `/etc/shadow` is `640 root:shadow`: a normal user must change their password without being root.
- `sudo` must be root to switch identity after checking `sudoers`. `/usr/bin/sudo` is a link to `/usr/lib/cargo/bin/sudo` (the Rust version); the older `sudo.ws` is also installed and SUID, so there are two SUID implementations of the same tool.
- `vmware-user-suid-wrapper` comes from VMware Tools (specific to this VM).

### Candidates to remove on a real server (for module 6)
- `ntfs-3g`: no NTFS disk to mount.
- `pppd`: no modem or dial-up use.
- `pkexec`: not needed on a server, and it had a famous privilege-escalation flaw (PwnKit, 2021).
- `brltty` (creates `/var/lib/BrlAPI`): braille terminal support, not needed.

Not changed in this module, to avoid breaking anything. They are recommendations.

### World-writable
- Files writable by everyone: **0**.
- Directories writable by everyone without sticky bit: **0**.
- Directories writable by everyone with sticky bit (normal): `/tmp`, `/var/tmp`, `/var/crash`, `/var/metrics`, `/var/lib/BrlAPI` and the private `tmp` directories that systemd gives to services (colord, chrony, polkit, upower...).
- `/dev/shm` does not appear because `-xdev` skips other filesystems (it is a tmpfs). A scan without `-xdev` would cover it.

## Evidence
- `evidence/permissions-before.png`
- `evidence/medina-tree.png`
- `evidence/setgid-test.png`
- `evidence/access-tests.png`
- `evidence/acl-carol.png`
- `evidence/acl-dev-default.png`

## Lessons
- Permissions have three layers: owner/group/others, ACLs for exceptions, and the umask for the defaults. Checking only one gives wrong conclusions.
- setgid sets the group of new files, not their permissions. A default ACL or a suitable umask is needed for real teamwork.
- ACLs avoid adding someone to a powerful group just to give one small right.
- A SUID inventory is a cheap audit: every entry should have a reason to exist.
- I verified my own expectations instead of trusting them: the files were `644`, not `664`, and `/dev/shm` was outside the scan.
- Pasting commands into the terminal sometimes adds `^[[200~` or a trailing `~`; typing short commands one by one avoids false errors.

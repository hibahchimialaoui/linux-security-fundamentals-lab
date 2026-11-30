# Module 2: Users, groups and sudo (least privilege)

## Goal
Give each person only the access they need: separate accounts for developers, operators and an auditor, a very narrow sudo right for operators, a password aging policy, and a check for risky accounts.

## Environment
Server `srv-medina` (Ubuntu 26.04.1 LTS). All commands run on the server. Test passwords were chosen for the lab and are not recorded.

## Plan and results

| # | Task | Result |
|---|---|---|
| 1 | Check the starting state of the accounts | Only one real user: `hiba` (UID 1000), member of `sudo` and `adm` |
| 2 | Create groups `dev` and `ops` | Created (GID 1001 and 1002) |
| 3 | Create users `alice`, `bob`, `carol` | Created (UID 1003, 1004, 1005), each with a home directory and `/bin/bash` |
| 4 | Assign groups | `alice` in `dev`, `bob` in `ops`, `carol` in `adm` |
| 5 | Limited sudo right for `ops` | `/etc/sudoers.d/ops`, validated with `visudo` |
| 6 | Test the sudo right with `bob` | Allowed commands work, everything else is refused |
| 7 | Password aging for `alice` | Max 90 days, min 1 day, warning 7 days |
| 8 | Lock the root password | `root` was already locked by default (`L`) |
| 9 | Audit risky accounts | UID 0 only for `root`, no empty passwords, only `hiba` in `sudo` |

## Commands used
```bash
# Groups and users
sudo groupadd dev
sudo groupadd ops
sudo adduser alice
sudo adduser bob
sudo adduser carol

# Group membership (-a is essential: append, do not replace)
sudo usermod -aG dev alice
sudo usermod -aG ops bob
sudo usermod -aG adm carol

# Narrow sudo right for the ops group
sudo visudo -f /etc/sudoers.d/ops
sudo chmod 0440 /etc/sudoers.d/ops
sudo visudo -c
sudo -l -U bob

# Password aging
sudo chage -M 90 -m 1 -W 7 alice
sudo chage -l alice

# Root account and risky accounts
sudo passwd -S root
sudo passwd -l root
awk -F: '($3==0){print $1}' /etc/passwd
sudo awk -F: '($2==""){print $1}' /etc/shadow
getent group sudo
```

## The sudo rule
`/etc/sudoers.d/ops` contains one line:
```
%ops ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```
Members of `ops` can restart nginx and read its status as root, nothing else. The rule uses the full command path and the exact arguments, with no wildcard. The file was created with `visudo -f`, which checks the syntax before saving, so a typo cannot break sudo for everyone.

## Test results with `bob`
| Command | Result |
|---|---|
| `sudo systemctl status nginx` | Allowed |
| `sudo systemctl restart nginx` | Allowed |
| `sudo cat /etc/shadow` | Refused |
| `sudo systemctl stop nginx` | Refused (only `restart` is allowed) |
| `sudo systemctl status nginx --no-pager` | Refused (extra argument) |

The last test shows that a sudo rule matches the **exact** command line. That strictness is what makes it safe.

I also checked group-based access to files: `carol` (group `adm`) can read `/var/log/syslog`, and `alice` gets `Permission denied`.

## Observations and findings
- **`root` is locked by default on Ubuntu.** `passwd -S root` already showed `L` before I ran `passwd -l root`.
- **Short passwords are accepted when root creates an account.** `adduser` printed "BAD PASSWORD: less than 8 characters" but still accepted it. A real server needs an enforced password policy (minimum length and complexity through PAM).
- **The admin user is also in the `lxd` group.** Membership of `lxd` is effectively equivalent to root access, so it should be treated like admin rights. I left it unchanged for now.
- **New users are added to the `users` group by default.** Not a risk by itself, but good to know.
- **The sudoers file was created with mode 0640.** I changed it to 0440, the usual mode for files in `/etc/sudoers.d/`, so nobody can edit a rule by accident.
- **Only `hiba` is in the `sudo` group.** `alice`, `bob` and `carol` have no general admin rights, only the access given to their group.

## Evidence
- `evidence/users-before.png`
- `evidence/groups-created.png`
- `evidence/users-created.png`
- `evidence/groups-assigned.png`
- `evidence/sudoers-ops.png`
- `evidence/bob-sudo-test.png`
- `evidence/chage-alice.png`
- `evidence/root-locked.png`
- `evidence/audit-comptes.png`

## What I learned and what went wrong
- `usermod -aG` needs the `-a`. Without it the user loses every other group.
- `visudo` is the safe way to edit sudo rules because it validates before saving.
- Copying commands into the terminal added stray characters (`^[[200~` and a trailing `~`) in two commands. The commands failed or were refused, so I retyped them. Typing commands by hand avoids this.
- Least privilege is about being precise. A narrow rule with exact commands is safer than a wide rule with wildcards.

## Next
Module 3: file permissions, ACLs and a review of SUID files.

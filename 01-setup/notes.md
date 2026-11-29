# Module 1: Baseline and Lynis score before hardening

## Goal
Record the default state of the server (OS, network, open ports, running services) and get a security score **before** changing anything, so every later fix can be measured.

## Environment
| Machine | Role | Network |
|---|---|---|
| `srv-medina` | Ubuntu 26.04.1 LTS (kernel 7.0.0-43), target server | Host-only lab network (+ a temporary NAT adapter for package installs) |
| `kali-attacker` | Kali Linux, used for modules 5 and 7 | Host-only lab network |

Both VMs run on VMware. Attacks will only target my own server on the isolated Host-only network.

## What I did
```bash
sudo apt install -y lynis nginx ufw fail2ban auditd acl
lsb_release -a
uname -r
ip -br a
sudo ss -tulpn
sudo systemctl list-units --type=service --state=running
sudo lynis audit system --quick | tee ~/lynis-before.txt
sudo grep hardening_index /var/log/lynis-report.dat
```

## Baseline results

**Lynis hardening index: 60 / 100** (267 tests, 1 warning, 40 suggestions)

Components detected by Lynis:
- Firewall: **not active**
- Intrusion detection software: present (fail2ban)
- Malware scanner: not found

### Listening ports (before any hardening)
| Port | Protocol | Program | Exposed to |
|---|---|---|---|
| 80 | TCP | nginx | all interfaces (IPv4 and IPv6) |
| 5353 | UDP | avahi-daemon | all interfaces |
| 53 | TCP/UDP | systemd-resolved | localhost only |
| 323 | UDP | chronyd | localhost only |
| 631 | TCP | cupsd | localhost only |
| 22 | TCP | sshd (started by `ssh.socket`) | all interfaces, **appeared after the baseline** (see below) |

SSH was not installed when I ran the Lynis baseline. I installed `openssh-server` right after (needed for module 6), so port 22 shows up in the later `ss` capture and the score of 60 has no SSH tests in it. SSH currently runs with default settings and will be hardened in module 6.

The server's lab IP on the Host-only network is `192.168.233.128` (the NAT adapter is disconnected).

### Services
33 services are running. The server is an Ubuntu **Desktop** install, so it runs many services that a server does not need: `gdm`, `cups`, `cups-browsed`, `avahi-daemon`, `ModemManager`, `snapd`, `wpa_supplicant`, `colord`, `power-profiles-daemon`.

## Findings and where I will fix them
| Finding (Lynis) | Module |
|---|---|
| No password aging policy, no default umask hardening (AUTH-9286, AUTH-9328) | 2 |
| Cron files and directories permissions (FILE-7524) | 3 |
| Unneeded services (cups, avahi, ModemManager...) and systemd service exposure | 4 |
| No firewall active (FIRE-4590) | 5 |
| nginx without HTTPS (HTTP-6710) | 5 |
| fail2ban uses `jail.conf`, should use `jail.local` (DEB-0880) | 6 |
| Login banner is weak (BANN-7126, BANN-7130) | 6 |
| auditd is enabled but has an empty ruleset (ACCT-9630) | 7 |
| sysctl values differ from the recommended profile (KRNL-6000) | 9 |
| No GRUB password (BOOT-5122) | 9 |
| No file integrity tool, no malware scanner (FINT-4350, HRDN-7230) | 9 |
| Reboot needed after kernel update (KRNL-5830) | now |

## Evidence
- `evidence/ip-br-a.png`
- `evidence/ss-tulpn.png`
- `evidence/lynis-before-score.png`
- `evidence/kali-ping-server.png`: Kali (`192.168.233.129`) reaches the server (`192.168.233.128`) with `ttl=64` and 0% packet loss, so both machines are on the same isolated Host-only network.

## Lab network check
My first ping from Kali answered with `ttl=128` and Kali had an address in the NAT range (`192.168.199.x`). A Linux host normally answers with `ttl=64`, so the reply was going through my Windows host and not directly to the server. I moved Kali to the Host-only network. After that Kali got `192.168.233.129` and the ping showed `ttl=64`. This matters because the scans and attacks in modules 5 and 7 must stay on an isolated network.

## What I learned and what went wrong
- The Host-only network has no Internet access, so the first `apt install` failed with "network unreachable". I added a temporary NAT adapter to install the tools, then planned to disconnect it before the attack modules.
- My first Lynis run was interrupted with Ctrl+C. Lynis waits for Enter between sections unless `--quick` is used, and the audit takes a few minutes, so I re-ran it with `--quick`.
- Lynis was in French, so the score label differs ("Hardening index" is still shown in the report). Reading `hardening_index` from `/var/log/lynis-report.dat` works in any language.
- A default Desktop install exposes more than I expected: port 80 and mDNS (5353) are reachable from the network even before I installed anything on purpose.

## Next
Module 2: users, groups and sudo with least privilege.

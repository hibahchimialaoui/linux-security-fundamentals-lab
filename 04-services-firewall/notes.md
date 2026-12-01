# Module 4: Services, systemd, nmap scan and ufw firewall

## Goal
Know what runs on the server and control it with systemd, then see the server the way an outsider does (nmap from Kali) and close everything that is not needed with a firewall (ufw), comparing the scan before and after.

## Tasks

| # | Task | Key command | Evidence |
|---|---|---|---|
| 1 | See what runs (processes, SSH, journal) | `ps aux`, `systemctl status ssh`, `journalctl` | in notes |
| 2 | Check and run nginx | `systemctl status nginx`, `curl -I` | in notes |
| 3 | Create my own systemd service `medina-heartbeat` | script + `.service` unit | in notes |
| 4 | Troubleshoot the permission problem and fix it without root | `journalctl -u`, `chown`, `chmod` | `heartbeat-fixed.png` |
| 5 | Scan the server from Kali before the firewall | `nmap -sS -sV -p-` | `nmap-before.png` |
| 6 | Enable ufw (deny incoming, allow 22 and 80) | `ufw default deny incoming`, `ufw allow` | `ufw-status.png` |
| 7 | Scan again and compare | `nmap` | `nmap-after.png` |

## Results

### 1. What runs
- The biggest memory consumers are desktop programs (`gnome-shell`, `evolution`, `ptyxis`, `ding`): this server runs a full graphical desktop. A real server would use Ubuntu Server without a GUI, which reduces the attack surface.
- SSH is started on demand by `ssh.socket`. Before any connection, `ssh.service` shows `inactive (dead)` even though port 22 is open: the socket listens on `0.0.0.0:22` and `[::]:22` and wakes up `sshd` at the first connection. I proved it with `ssh-keyscan localhost`, after which `ssh.service` became `active (running)`.
- The `ssh-keyscan` left traces in the journal (`Connection closed ... [preauth]`, `no matching host key type found`): a network scan leaves marks in logs.

### 2. nginx
- Already installed (version 1.28.3), `enabled` and `active (running)` since boot.
- `curl -I http://localhost` returns `HTTP/1.1 200 OK` and the header `Server: nginx/1.28.3 (Ubuntu)`.
- Port 80 listens on `0.0.0.0` and `[::]`.
- Finding: the `Server` header reveals the software and its version (information disclosure). Fix: `server_tokens off;`.

### 3 and 4. Own service and troubleshooting
- Script `/opt/medina/heartbeat.sh` writes a line every 30 seconds to `/var/log/medina-heartbeat.log`. Unit file `medina-heartbeat.service` runs it as user `nobody` with `Restart=on-failure`.
- Problem: the service was `active (running)`, yet the log file did not exist. The journal showed `/opt/medina/heartbeat.sh: ligne 3: /var/log/medina-heartbeat.log: Permission non accordée`.
- Cause: `nobody` cannot create files in `/var/log`, which belongs to root. The script keeps looping after a failed write, so systemd sees a healthy process. **`active (running)` does not prove the service works; the journal does.**
- Fix without running the service as root: create the file in advance and give it to the service user.

```bash
sudo touch /var/log/medina-heartbeat.log
sudo chown nobody:nogroup /var/log/medina-heartbeat.log
sudo chmod 640 /var/log/medina-heartbeat.log
sudo systemctl restart medina-heartbeat
```

- Result: file `-rw-r----- nobody nogroup`, a new line every 30 seconds (10:51:55, 10:52:25, 10:52:55...), no error in the journal.
- Cleaner alternative to document: the `LogsDirectory=` directive, which makes systemd create the log directory with the right owner.

### 5. Scan before the firewall
Command (from Kali, `192.168.233.129`, against `192.168.233.128`):

```bash
sudo nmap -sS -sV -p- -oN ~/nmap-before.txt 192.168.233.128
```

- Open: `22/tcp` OpenSSH 10.2p1 Ubuntu, `80/tcp` nginx 1.28.3.
- `Not shown: 65533 closed tcp ports (reset)`.
- nmap also identified the OS family (Linux) and the VMware MAC address.
- Duration: 33.74 seconds.

### 6. ufw firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
sudo ufw status verbose
```

- SSH and web are allowed **before** enabling ufw, otherwise the admin would be cut off.
- Status: active, default `deny (incoming)` and `allow (outgoing)`, rules for 22/tcp and 80/tcp in IPv4 and IPv6, logging `on (low)`.
- `curl -I http://localhost` still returns `200 OK`.

### 7. Scan after the firewall

```bash
sudo nmap -sS -sV -p- -T4 --max-retries 1 -oN ~/nmap-after.txt 192.168.233.128
```

| | Before | After |
|---|---|---|
| Open ports | 22, 80 | 22, 80 |
| Other ports | 65533 `closed` (reset) | 65533 `filtered` (no-response) |
| Duration | 33.74 s | 1025.49 s (about 17 min) |

- The firewall did not change what is exposed on purpose (22 and 80), but an attacker no longer learns anything about the other ports, and the scan is about 30 times slower.
- Version banners of the open services are still visible (OpenSSH 10.2p1, nginx 1.28.3).

**Question: what is the difference between `filtered` and `closed`?**
- `closed`: the host answers (a TCP reset) saying nothing listens on that port. The scan is fast and reveals that the host is alive and which ports are unused.
- `filtered`: no answer, because a firewall drops the packet. nmap cannot tell whether the port is open, and has to wait for timeouts, so the scan is much slower.

### Seeing the scan on the server
- `journalctl -k | grep UFW` shows `[UFW BLOCK]` lines with `SRC=192.168.233.129` (Kali) and a different `DPT` each time: the signature of a port scan.
- The source port stays almost the same (`SPT=40111`, `40109`), typical of nmap SYN scans.
- Only a few lines were logged (counter 19, then 22) although tens of thousands of ports were probed: at log level `low`, ufw rate-limits what it records. A journal does not show every blocked packet; detection needs a higher log level or a dedicated tool (module 5).

## Recommendations for next modules
- Hide the nginx version (`server_tokens off`).
- Restrict SSH (key-only login, limited users, `ufw limit 22/tcp`) and detect brute force (module 5).
- Remove the graphical desktop on a real server.
- Remove unneeded SUID tools and packages found in module 3 (`ntfs-3g`, `pppd`, `pkexec`, `brltty`) (module 6).

## Evidence
- `evidence/heartbeat-fixed.png`
- `evidence/nmap-before.png`
- `evidence/ufw-status.png`
- `evidence/nmap-after.png`

## Lessons
- A service in `active (running)` state can still fail silently: always read its journal.
- A service should run with the fewest rights possible; fix its permissions rather than switching it to root.
- Allow your own access (SSH) before enabling a deny-by-default firewall.
- A firewall changes what attackers can learn and how long they need, but it does not fix vulnerable software on open ports.
- `inactive (dead)` for a socket-activated service does not mean the port is closed.
- Nmap only prints progress when a key is pressed; `Ctrl+C` would leave the output file incomplete.

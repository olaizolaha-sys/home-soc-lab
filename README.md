# home-soc-lab

Hands-on SOC home lab for practicing Linux system monitoring, SSH investigation, network analysis, and security automation.

Built to practice the day-to-day work of a SOC analyst — triaging authentication logs, enumerating services, verifying defensive controls, and turning repeated checks into detection scripts — in an isolated environment where attack activity can be generated and observed safely.

## Lab architecture

Two VirtualBox virtual machines on an isolated host-only network:

| Machine | Role |
| --- | --- |
| Kali Linux | Testing / analyst machine — generates controlled network and SSH activity |
| Ubuntu Linux (`ubuntu-lab`) | Monitored system — runs SSH, with Fail2ban and nftables as defensive controls |

Connectivity between the machines is verified with `ping` before each exercise. Full setup details: [`docs/lab-setup.md`](docs/lab-setup.md)

## What's in here

### Detection scripts — [`scripts/`](scripts/)

- **[`ssh-detector.sh`](scripts/ssh-detector.sh)** (Bash) — Queries the last 30 minutes of SSH logs with `journalctl`, extracts source IPs from failed-password events, counts failures per IP, and raises an alert when an IP reaches the threshold of 3 failed attempts — a simple threshold-based brute-force detector.
- **[`ssh_detector.py`](scripts/ssh_detector.py)** (Python) — Follows SSH logs in real time, uses regular expressions to extract source IPs from failed-login events, tracks attempts per IP, and alerts when the threshold of 3 is reached.

### Investigation process — [`docs/`](docs/)

- **[`soc-startup-checklist.md`](docs/soc-startup-checklist.md)** — A repeatable 12-step Linux investigation startup checklist: identify the system and user, review network configuration, verify connectivity, enumerate services with Nmap, review and filter SSH logs, inspect processes and user accounts, verify Fail2ban and nftables, then make an initial analyst assessment (expected / noteworthy / suspicious) — without declaring compromise from a single event.
- **[`lab-setup.md`](docs/lab-setup.md)** — Lab architecture and setup notes.

## Skills practiced

- Linux log analysis and triage (`journalctl`, `grep`, `awk`, `sort`, `uniq`)
- SSH brute-force detection logic (threshold-based alerting)
- Network service enumeration (Nmap `-sV`)
- Defensive control verification (Fail2ban `sshd` jail, nftables ruleset)
- Security automation in Bash and Python (subprocess, regex parsing, real-time log monitoring)
- Structured incident triage and analyst documentation

## Tools

VirtualBox · Kali Linux · Ubuntu Linux · Nmap · Fail2ban · nftables · Bash · Python

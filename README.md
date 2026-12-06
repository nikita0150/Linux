# Ultimate Linux Guide

This repository is created to serve as a revision notes for the YouTube course created by **Abhishek Veeramalla**(`iam-veeramalla` on GitHub) on his youtube channel - `Abhishek.Veeramalla`.

Following topics are covered as part of the course and documentation.

- Fundamentals of Linux
- Linux vs Windows
- Core components of Linux
- Setup Linux on Windows & MacOS
- Linux folder structure
- Linux user management
- Linux file management
- VI Editor shortcuts (commonly used)
- File permissions
- Process management
- Linux system monitoring
- Basic Networking in Linux
- Disk and Storage management in Linux

Please refer to the folders at the root level of this repository to go through the documentation. 

# Top Linux Commands You Should Know
---
## 1. Process Monitoring

| # | Command | Purpose |
|---|---------|---------|
| 1 | `top` | Monitor system performance in real time |
| 2 | `htop` | Visual / colourful version of `top` |
| 3 | `ps` | List running processes with PID |
| 4 | `ps aux` | Process information (snapshot, **not** real time) |
| 5 | `pgrep <process-name>` or `ps aux \| grep nginx` | Find a process by name |
| 6 | `pstree` | Hierarchy (tree) of all processes |
| 7 | `pstree <process/app>` | Tree for one particular process |

## 2. Network Commands

| # | Command | Purpose |
|---|---------|---------|
| 8 | `netstat` | Inspect network connections |
| | `ss -tuln` | Ports that are already in use (listening) |
| 9 | `sudo tcpdump` | Capture network packets (used to debug latency / traffic issues) |
| | `sudo tcpdump -i en0 port <port-number>` | Capture traffic on one interface and port |
| 10 | `ifconfig` | Show network interfaces |
| 11 | `ping` | Check if a host is reachable |
| 12 | `traceroute` | Show the path packets take to a host (install if not present) |

## 3. Disk and Memory

| # | Command | Purpose |
|---|---------|---------|
| 13 | `df -h` | Check disk utilization |
| 14 | `du -sh opt` | Check size of a particular folder |
| 15 | `free -h` | Check memory (RAM) usage |
| 16 | `df` + `du -sh` | Use together: `df` finds the full disk, `du` finds which folder is using the space |

## 4. Logs and Services

| # | Command | Purpose |
|---|---------|---------|
| 17 | `journalctl` | Complete logs of all services |
| | `journalctl -u nginx` | Logs of one service (nginx) |
| 18 | `lsof -i :8085` | List open files / see which process is using port 8085 |
| 19 | `tail` | Check the last lines of a file |
| | `ls /var/log/` | List log files |
| | `head -n 10 /var/log/auth.log` | First 10 lines of a file |

## 5. Shortcuts

| # | Command | Purpose |
|---|---------|---------|
| 20 | `history` | Show previously used commands |
| | `Ctrl + R` | Search through previous commands |
| 21 | `export PS1="Nikita $: "` | Change the terminal prompt text |

---

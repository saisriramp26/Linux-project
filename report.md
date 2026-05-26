# Linux Environment & Productivity Tools
### Assignment – 1 &nbsp;|& Name:Sai_Sri_Ram;·&Enroll.no:24STUCHH011030;·&ph.no:9705287749;·&company_name:Go-green_technologies_pvt_.ltd

---

> *Linux is not just an OS — it's a mindset. Once you're comfortable in the terminal, everything else feels slow.*

---

## 1. Introduction

Linux runs the world — from Android phones to NASA servers. It's open-source, rock-solid, and the go-to environment for developers, sysadmins, and security researchers. This assignment walks through setting it up on Windows, mastering the terminal, writing scripts, and pushing code to GitHub.

---

## 2. WSL Setup — Ubuntu on Windows

**What is WSL?** Windows Subsystem for Linux runs a real Ubuntu terminal inside Windows. No dual boot. No VM. Just one command.

```powershell
# In PowerShell (Administrator)
wsl --install        # installs Ubuntu automatically
wsl                  # launch after restarting
```

On first launch, set a username and password. Done.

---

## 3. Linux Environments at a Glance

```
+-----------------+--------------+-----------------+------------------+
| Feature         | Native Linux | WSL             | Virtual Machine  |
+-----------------+--------------+-----------------+------------------+
| Performance     | High         | Good            | Moderate         |
| Setup Effort    | Medium       | Easy (1 cmd)    | Medium           |
| Hardware Access | Full         | Limited         | Virtualized      |
| Best For        | Power users  | Students / devs | Isolated testing |
+-----------------+--------------+-----------------+------------------+
```

---

## 4. Terminal Commands — Cheat Sheet

### Files & Directories

| Command | What it does | Example |
|---|---|---|
| `pwd` | Show current path | `-> /home/xname` |
| `ls` | List files | `-> backup.sh report.md` |
| `ls -la` | List with hidden + permissions | `-> drwxr-xr-x ...` |
| `mkdir` | Create folder | `mkdir Projects` |
| `mkdir -p` | Create nested folders | `mkdir -p a/b/c` |
| `cd` | Change directory | `cd Projects` |
| `cd ..` | Go up one level | — |
| `cd ~` | Go to home | — |

### Users & Network

| Command | What it does | Example |
|---|---|---|
| `whoami` | Show logged-in user | `-> xname` |
| `passwd` | Change password | `passwd xname` |
| `ping` | Test connectivity | `ping google.com` |

### Package Management

```bash
sudo apt update            # always run this first
sudo apt install gcc       # C compiler
sudo apt install git       # version control
```

---

## 5. Shell Scripts

Scripts save time — write once, run whenever needed. Always start with `#!/bin/bash`.

**Backup a file**
```bash
#!/bin/bash
cp file.txt backup.txt
echo "Backup done"
```

**Auto-create project folders**
```bash
#!/bin/bash
mkdir -p ProjectFolder/{src,docs,tests}
echo "Structure ready"
```

**System snapshot**
```bash
#!/bin/bash
echo "-- System --" && uname -a && date && hostname
```

**Resource monitor**
```bash
#!/bin/bash
echo "-- Memory --" && free -m
echo "-- CPU --"    && top -bn1 | head -15
```

---

## 6. Dev Tools — Quick Reference

| Tool | Role | One-liner |
|---|---|---|
| `gcc` | Compile C/C++ | `gcc main.c -o app` |
| `gdb` | Debug step-by-step | `gdb ./app` |
| `make` | Automate builds | `make` |
| `git` | Version control | `git init` |
| `nano` | Beginner editor | `nano file.txt` |
| `vim` | Power editor | `vim file.txt` |
| `valgrind` | Memory leak checker | `valgrind ./app` |

---

## 7. Pandoc — Markdown to PDF

```bash
nano report.md                            # write in Markdown
pandoc report.md -o report.pdf            # convert to PDF
pandoc report.md -o report.pdf \
       --metadata title="Assignment 1"    # with title
```

Save in nano: `Ctrl+O` &nbsp;&nbsp; Exit: `Ctrl+X`

---

## 8. Git & GitHub — Full Workflow

```bash
git init                               # start tracking
git add .                              # stage everything
git commit -m "first commit"           # save snapshot
git push                               # upload to GitHub
git pull                               # sync latest changes

# First-time remote setup
git remote add origin https://github.com/user/repo.git
git branch -M main
git push -u origin main
```

---

## 9. Conclusion

| Covered | Why it matters |
|---|---|
| WSL Setup | Linux on Windows, zero friction |
| Terminal Commands | Navigate and manage files fast |
| Shell Scripts | Automate anything repetitive |
| Dev Tools | Build, debug, and test programs |
| Git + GitHub | Track, backup, and share code |

Linux rewards patience. Every command you learn compounds — the terminal gets faster, the work gets cleaner.

---

## 10. References

| # | Resource | Link |
|---|---|---|
| 1 | Ubuntu | https://ubuntu.com |
| 2 | GitHub Docs | https://github.com |
| 3 | Pandoc | https://pandoc.org |
| 4 | Bash Manual | https://gnu.org/software/bash/manual |
| 5 | Git Docs | https://git-scm.com/doc |

---
*Assignment – 1 &nbsp;·&nbsp; Linux Environment & Productivity Tools*

# Linux Lesson 1: First steps (full notes)

## 1. The big picture (definitions)

| Term | Meaning |
|---|---|
| **Operating system (OS)** | Software that manages the hardware (CPU, memory, disk, network) and lets programs run. Windows, Linux and macOS are operating systems. |
| **Kernel** | The core of the OS. It talks to hardware and controls processes, memory, files and devices. **Linux is technically the kernel.** |
| **Distribution (distro)** | A complete OS built around the Linux kernel: kernel + tools + package manager. Examples: **Ubuntu**, Debian, Red Hat Enterprise Linux (RHEL), Amazon Linux. Yours is Ubuntu. |
| **Shell** | The program that reads the commands you type and asks the kernel to run them. The most common shell is **bash**. |
| **Terminal** | The window where you type. It runs a shell inside it. |

**Why DevOps and cloud work depends on Linux:** most cloud servers (EC2, Azure VMs), most containers (Docker), and most CI/CD runners run Linux. You manage them by typing commands, usually over SSH, with no mouse.

## 2. Your setup

Windows -> **WSL2** (a real Linux kernel running inside Windows) -> **Ubuntu**.
Open it from the Start menu (type "Ubuntu") or by typing `wsl` in PowerShell.

**The prompt** tells you where you are:

```
student@LAPTOP:~$
```

- `student`: your user name
- `@LAPTOP`: the computer name
- `~`: your current folder (`~` means your home folder)
- `$`: you are a normal user. (`#` would mean root, the all-powerful administrator.)

## 3. The filesystem: one tree starting at `/`

Linux has no C: or D: drives. Everything hangs from one root, `/`.

| Directory | What it holds |
|---|---|
| `/` | Root: top of everything |
| `/home` | Users' personal folders (`/home/yourname`, also written `~`) |
| `/root` | Home folder of the root user |
| `/etc` | **Configuration files** (system and services) |
| `/var` | Data that changes: logs in `/var/log`, web files, databases |
| `/usr` | Installed programs and libraries |
| `/bin`, `/sbin` | Essential commands (user and admin) |
| `/tmp` | Temporary files, cleared on reboot |
| `/opt` | Optional third-party software |
| `/dev` | Devices appear as files |
| `/proc` | Live information about processes and the kernel |
| `/mnt/c` | **In WSL only:** your Windows C: drive |

> Tip: keep your work inside your Linux home (`~`), not under `/mnt/c`. It is much faster.

## 4. Paths

- **Absolute path:** starts with `/`, works from anywhere. `/home/student/devops-lab`
- **Relative path:** starts from where you are now. `devops-lab/week1`
- Special names: `.` = current folder, `..` = parent folder, `~` = your home, `-` = the previous folder you were in.

## 5. Anatomy of a command

```
command  [options]  [arguments]
ls       -l         /etc
```

Options change behaviour (`-l` = long listing). Arguments say what to act on. Linux is **case-sensitive**: `Notes.txt` and `notes.txt` are different files.

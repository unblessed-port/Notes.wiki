# 1. who / w / lsof

```bash
# lists currently logged in users
who
# shows active sessions and what users are doing
w
```

```bash
# list of open files
sudo lsof
```

```bash
# lists open files by user
sudo lsof -u <username>
```

**Red team**
- Before escalation or exfil, check who is active and what files are in use
  - use lsof or w 
- If I drop a payload, I check if AV already has it open
  - `sudo lsof | grep <file name>`
  - If the output has AV reading it, I've been detected
- If covering my tracks, I can check for files open by `root` that might be logging or monitoring
  - `sudo lsof -u root`
- look for files like
  - `/var/log/auth.log`
  - my payload

- - -

# 2. Linux Updates and Downloads

| Task                                 | Ubuntu                        | Centos                                                       |
| ------------------------------------ | ----------------------------- | ------------------------------------------------------------ |
| Download but don't install a package | sudo apt download `<package>` | yum install --downloadonly --downloaddir=`<dir>` `<package>` |

- `dpkg` (Debian Package – **LOW LEVEL**) → Debian package manager backend  
  - **DOES NOT RESOLVE DEPENDENCIES**  
  - Raw tool installing `.deb` files
- `rpm` (Red Hat Package Manager – **LOW LEVEL**)  
  - Red Hat equivalent of `dpkg`
- `apt` (Advanced Packaging Tool – **HIGH LEVEL**)  
  - Front-end to automate `dpkg`  
  - **RESOLVES DEPENDENCIES**
- `yum` (Yellowdog Updater – **HIGH LEVEL**)  
  - Like `apt` but for Red Hat-based systems (CentOS, RHEL, Fedora)  
  - **RESOLVES DEPENDENCIES**

**Where do APT and YUM look to update packages?**
- **APT**
  - `/etc/apt/sources.list`
  - `/etc/apt/sources.list.d/`
- **YUM**
  - `/etc/yum.repos.d/`
  - Each `.repo` file defines:
    - `baseurl`
    - `gpgkey`
    - `enabled=1`

- - -

# 3. Python

## 3.1 pip basics

- How do you install a pip package?
```bash
pip install package
# Install using a specific Python version
python3.11 -m pip install requests
```

- What is a `.whl` file?
  - **Wheel** file → pre-built binary package for Python.

```bash
pip install file.whl
```

## 3.2 Python Virtual Environment

Create an **isolated Python environment** where you can:
- Install packages without affecting the system Python
- Run scripts using specific versions of tools
- Avoid conflicts or detection by sysadmins or EDRs

When should you use one?
- Run tools without installing them system-wide (less detectable)
- Safely try libraries or PoCs without polluting system packages
- Pin exact package versions to avoid breaking changes
- Multiple projects, each with their own dependencies

```bash
python3 --version
sudo apt install python3-venv

# python3 -m venv: Python’s built-in virtualenv creator
# venv-name: name of the new directory/environment
python3 -m venv venv-name

# Activate
source venv-name/bin/activate

# Prompt will change when "inside" virtual environment
(venv-name) user@host:~$

# Install packages without polluting system Python
# Installs into `venv-name/lib/...`, NOT `/usr/lib/`
# Only active when the virtual environment is active
pip install requests

# Deactivate the environment
deactivate
```

- - -

# 4. chroot - change root

- Creates a new root filesystem environment for a process, isolating it from the rest of the system
- Tricks program into thinking it's running in the `root /` directory, when it's actually confined in a subdirectory
  - “Temporarily treat `/mnt` as the root `/` directory for all processes I run next.”

**Use cases**
- Recovery → Fix a broken OS by booting into a live USB and `chroot`-ing into the real disk
- Software testing → Safely run apps in isolated file system
- Jail process → Restrict access to the rest of the system
- Reinstall GRUB → Can't reinstall GRUB unless system thinks it's booted

**Red team**
- `chroot` is not a sandbox and a malicious process with root can break out unless restricted

- - -

# 5. How to find and manipulate files in Linux

## 5.1 `find` (Search for files and directories)

**Basic syntax**
```bash
find directory options expression
```

**Example:**
```bash
# Find a file named apache2 starting at the root directory
find / -type f -name apache2

# Use asterisks for wildcards (find any file ending with apache2)
find /etc -type f -name 'apache2.*'
```

- `find` may be slow as it searches **everything**, so narrow the search path
- `find` matches names exactly unless you use wildcards

**Common flags**
- `-name` → Match filename (case-sensitive)
- `-iname` → Match filename (case-insensitive)
- `-type f` → Files only
- `-type d` → Directories only
- `-size +1M` → Files larger than 1MB
- `-exec CMD {} \;` → Run a command on the results  
  - `CMD` is a shell command  
  - `{}` is a placeholder for the current file that `find` discovered  
  - `\;` tells `find` where the command ends (the backslash escapes the `;`)

```bash
# Find every .log file in /tmp and delete each one
find /tmp -name "*.log" -exec rm {} \;

# Mass-delete logs (secure overwrite) — careful!
find /var/log -name "*.log" -exec shred -u {} \;

# Clone only `.conf` files
find /etc -name "*.conf" -exec cp {} /tmp/loot/ \;
```

## 5.2 `cp` (Creates duplicate file in new location)

```bash
# Makes new oldfile and copies it to a directory and names it newfile.
touch oldfile
cp oldfile /home/kali/newdirectory/newfile
```

**Flags**
- `-r` → recursive copy (for directories)
- `-p` → preserve timestamps and metadata
- `-v` → verbose output

**Red team**
- Copy entire directory with `-r` to preserve for offline analysis

## 5.3 `locate` (Instant file search via index)

- Fast because it searches an indexed DB, not the live file system

```bash
# Update the DB
sudo updatedb
# Command
locate *.log
```

## 5.4 `dd` (Low-level disk copying/cloning/wiping)

```bash
dd if=/dev/sda of=/mnt/usb/backup.img bs=4M status=progress
```

| Flag              | Purpose                   |
| ----------------- | ------------------------- |
| `if=`             | Input file/device         |
| `of=`             | Output file/device        |
| `bs=`             | Block size (e.g. 512, 4M) |
| `status=progress` | Show transfer stats       |

**Clone disk:**
```bash
dd if=/dev/sda of=disk.img bs=1M status=progress
```

**Wipe disk:**
```bash
dd if=/dev/zero of=/dev/sdX bs=1M
```

**Red team**
- Clone drives for offline exfil or overwrite evidence

## 5.5 `grep` (Search inside files)

```bash
grep "password" /etc/*
```

| Flag      | Purpose                        |
| --------- | ------------------------------ |
| `-r`      | Recursive (search directories) |
| `-i`      | Case-insensitive               |
| `-n`      | Show line number               |
| `--color` | Highlight match                |

`grep` can be used to search the output of a command such as:
```bash
# Searches `ps aux` for any instances of apache2
ps aux | grep apache2
```

## 5.6 `vim` (Powerful text editor)

| Command | Action                        |
|--------|-------------------------------|
| `i`    | Enter insert mode             |
| `Esc`  | Exit insert mode              |
| `:w`   | Save (write)                  |
| `:q`   | Quit                          |
| `:wq`  | Save and quit                 |
| `:q!`  | Force quit without saving     |

- - -

# 6. Compression and Encryption Tools in Linux

## 6.1 `tar` (Tape Archive — bundles files/directories together)

```bash
# Bundles 3 files together into a file called "firsttar.tar"
# -c create, -v verbose, -f write to file
tar -cvf firsttar.tar script1.sh script2.sh script3.sh

# View contents: -t list contents
tar -tvf firsttar.tar

# Extract: -x extract
tar -xvf firsttar.tar
```

## 6.2 `xz` (Compress .tar or large files)

```bash
# Compress
xz file.txt

# Decompress
xz -d file.txt.xz
```

## 6.3 7zip (Compression with encryption)

```bash
sudo apt install p7zip-full

# Compress
7z a archive.7z /path/to/target

# Decompress
7z x archive.7z
```

## 6.4 `bz` (bzip2)

```bash
# Compress
bzip2 file.txt

# Decompress
bunzip2 file.txt.bz2

tar -xvjf archive.tar.bz2
```

## 6.5 `gunzip` / `gzip` (most common)

```bash
# Compress
gzip file.txt

# Decompress
gunzip file.txt.gz

tar -xvzf archive.tar.gz
```

- - -

# 7. `systemd` and `systemctl`

## 7.1 Common Commands

| Command                                 | Action                                      |
|-----------------------------------------|---------------------------------------------|
| `sudo systemctl start <service>`        | Start a service immediately                 |
| `sudo systemctl stop <service>`         | Stop a service                              |
| `sudo systemctl restart <service>`      | Restart the service                         |
| `sudo systemctl enable <service>`       | Enable service to auto-start on boot        |
| `sudo systemctl disable <service>`      | Disable service from boot                   |
| `systemctl status <service>`            | Show service status                         |
| `systemctl is-enabled <service>`        | Check if service is enabled on boot         |

## 7.2 Unit File Locations

| Location               | Purpose                             |
| ---------------------- | ----------------------------------- |
| `/etc/systemd/system/` | Custom & persistent service files   |
| `/lib/systemd/system/` | Default service files from packages |
| `/run/systemd/system/` | Runtime/temporary unit files        |

## 7.3 systemd Summary

- `systemd` is the Linux init system that manages services, startup, logging, and more.
- Controlled via `systemctl`.
- See full docs: https://systemd.io

## 7.4 Red Team Tip

Use `systemctl` to:
- **Gain persistence** (`enable` custom services)
- **Disable defenses** (`stop` logging tools)
- **Inspect services** (`cat /lib/systemd/system/*.service`)

- - -

# 8. Change Ownership `chown` and Change Permissions `chmod`

## 8.1 `chown`

```bash
# Change ownership of a single file:
sudo chown alice file.txt

# Change both owner and group:
sudo chown alice:developers file.txt

# Recursively change ownership for a directory and everything in it:
sudo chown -R bob:admin /opt/toolkit/
```

## 8.2 `chmod`

### 8.2.1 File Permission Breakdown (Numeric Mode)

Each digit in a chmod permission (e.g. `755`) is a combination of:
- **Read** = 4
- **Write** = 2
- **Execute** = 1

Add them together for each role (Owner / Group / Others).

So `755` means:
- Owner: `7` = 4+2+1 = read, write, execute
- Group: `5` = 4+0+1 = read, execute
- Others: `5` = read, execute

| Digit | Permission                     | Binary Breakdown |
|------:|--------------------------------|------------------|
| `7`   | `rwx` = read + write + execute | 4 + 2 + 1        |
| `6`   | `rw-` = read + write           | 4 + 2            |
| `5`   | `r-x` = read + execute         | 4 + 1            |
| `4`   | `r--` = read only              | 4                |
| `0`   | `---` = no permissions         | 0                |

`drwxr-xr-x`
- `d` = it's a **directory**
- `rwx` = owner has **read, write, execute**
- `r-x` = group has **read, execute**
- `r-x` = others have **read, execute**
- Each 3 letter group is owner, group, everyone else

- - -

# 9. Linux File Locations / System Hierarchy

## 9.1 Optionally Installed Files
Non-default programs installed via things like:
- `apt install`
- `/opt/`
- `/usr/local/bin`: Custom binaries

## 9.2 User Binaries
These are **executables that users can run**, typically found in their `$PATH`.

**Common Locations**

| Path                     | Description                                            |
| ------------------------ | ------------------------------------------------------ |
| `/usr/bin/`              | Most standard Linux commands                           |
| `/bin/`                  | Essential binaries (e.g. `ls`, `cp`, `bash`)           |
| `/usr/local/bin/`        | Add-on tools manually installed                        |
| `/home/user/.local/bin/` | User-specific install path (e.g. `pip install --user`) |

## 9.3 System Binaries
These are tools for **system-level use**—used by the OS, root, or system services.

| Path               | Purpose                                                                     |
| ------------------ | --------------------------------------------------------------------------- |
| `/sbin/`           | System admin binaries (e.g. `reboot`, `mount`) — not in normal user `$PATH` |
| `/usr/sbin/`       | More system/admin tools (e.g. `iptables`, `sshd`)                           |
| `/lib/`, `/lib64/` | System libraries (`.so` files used by compiled binaries)                    |
| `/boot/`           | Kernel and bootloader files (`vmlinuz`, `initrd`)                           |
### 9.3.1 Command Lookup Examples

```bash
which ls
# /bin/ls

whereis sshd
# sshd: /usr/sbin/sshd /usr/share/man/man8/sshd.8.gz
```

## 9.4 Linux File System Tree

```
/
├── home/              → User home directories
│   └── user/          → e.g., /home/kali
├── etc/               → System configuration files
│   └── ssh/           → SSH server configs (e.g., sshd_config)
├── var/               → Logs, spools, caches
│   ├── log/           → System logs
│   └── tmp/           → Temporary runtime files
├── opt/               → Optional/3rd-party software
├── usr/               → User-installed software and libraries
│   ├── bin/           → User-level executables
│   ├── lib/           → Shared libraries for usr apps
│   └── local/         → Locally compiled software
├── bin/               → Essential user binaries (e.g., ls, cp)
├── sbin/              → Essential system binaries (e.g., reboot)
├── tmp/               → Temporary files (cleared on reboot)
├── dev/               → Devices as files (e.g., /dev/null, /dev/sda)
├── proc/              → Virtual runtime kernel data
├── sys/               → Virtual system/hardware info
└── boot/              → Kernel, GRUB, initrd
```

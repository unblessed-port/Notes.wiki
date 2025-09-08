- - -
# 1. `who` / `w` / `lsof` / `history`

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

```bash
# Show last commands
history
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
- `dnf` (Dandified Yum) - Improved `yum` in everyway~
  - Modern replacement of `yum` on modern RHEL-based systems
  - On RHEL 8+, even if you type yum, it's aliased to `dnf`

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
# 3. How to find and manipulate files in Linux

## 3.1 `find` (Search for files and directories)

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

## 3.2 `cp` (Creates duplicate file in new location)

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

## 3.3 `locate` (Instant file search via index)

- Fast because it searches an indexed DB, not the live file system

```bash
# Update the DB
sudo updatedb
# Command
locate *.log
```

## 3.4 `dd` (Low-level disk copying/cloning/wiping)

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

## 3.5 `grep` (Search inside files)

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

## 3.6 `vim` (Powerful text editor)

| Command | Action                        |
|--------|-------------------------------|
| `i`    | Enter insert mode             |
| `Esc`  | Exit insert mode              |
| `:w`   | Save (write)                  |
| `:q`   | Quit                          |
| `:wq`  | Save and quit                 |
| `:q!`  | Force quit without saving     |
- - -
# 4. `systemd` and `systemctl`

## 4.1 Common Commands

| Command                            | Action                               |
| ---------------------------------- | ------------------------------------ |
| `sudo systemctl start <service>`   | Start a service immediately          |
| `sudo systemctl stop <service>`    | Stop a service                       |
| `sudo systemctl restart <service>` | Restart the service                  |
| `sudo systemctl enable <service>`  | Enable service to auto-start on boot |
| `sudo systemctl disable <service>` | Disable service from boot            |
| `systemctl status <service>`       | Show service status                  |
| `systemctl is-enabled <service>`   | Check if service is enabled on boot  |
## 4.2 Unit File Locations

| Location               | Purpose                             |
| ---------------------- | ----------------------------------- |
| `/etc/systemd/system/` | Custom & persistent service files   |
| `/lib/systemd/system/` | Default service files from packages |
| `/run/systemd/system/` | Runtime/temporary unit files        |
## 4.3 systemd Summary

- `systemd` is the Linux init system that manages services, startup, logging, and more.
- Controlled via `systemctl`.
- See full docs: https://systemd.io
## 4.4 Red Team Tip

Use `systemctl` to:
- **Gain persistence** (`enable` custom services)
- **Disable defenses** (`stop` logging tools)
- **Inspect services** (`cat /lib/systemd/system/*.service`)

- - -
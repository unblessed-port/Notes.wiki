- - -
# 1. Linux File Locations / System Hierarchy

## 1.1 Optionally Installed Files

Non-default programs installed via things like:

- `apt install`
- `/opt/`
- `/usr/local/bin`: Custom binaries

## 1.2 User Binaries

These are **executables that users can run**, typically found in their `$PATH`.

**Common Locations**:

| Path                     | Description                                            |
| ------------------------ | ------------------------------------------------------ |
| `/usr/bin/`              | Most standard Linux commands                           |
| `/bin/`                  | Essential binaries (e.g. `ls`, `cp`, `bash`)           |
| `/usr/local/bin/`        | Add-on tools manually installed                        |
| `/home/user/.local/bin/` | User-specific install path (e.g. `pip install --user`) |
## 1.3 System Binaries

These are tools for **system-level use**—used by the OS, root, or system services.

| Path               | Purpose                                                                     |
| ------------------ | --------------------------------------------------------------------------- |
| `/sbin/`           | System admin binaries (e.g. `reboot`, `mount`) — not in normal user `$PATH` |
| `/usr/sbin/`       | More system/admin tools (e.g. `iptables`, `sshd`)                           |
| `/lib/`, `/lib64/` | System libraries (`.so` files used by compiled binaries)                    |
| `/boot/`           | Kernel and bootloader files (`vmlinuz`, `initrd`)                           |
### 1.2.1 Command Lookup Examples

```bash
which ls
# /bin/ls

whereis sshd
# sshd: /usr/sbin/sshd /usr/share/man/man8/sshd.8.gz
```
## 1.4 Linux File System Tree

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
- - -
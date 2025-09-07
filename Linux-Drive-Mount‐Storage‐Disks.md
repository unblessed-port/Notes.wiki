- - -
# 1. Mount a remote drive from Windows to Linux

```bash
# Install CIFS Utilities; verify `mount.cifs` exists with `which mount.cifs`
sudo apt update
sudo apt install cifs-utils

# Create a mount point
sudo mkdir -p /mnt/windows

# -t cifs: Use CIFS (SMB) protocol
# //<ip>/<share>: Path to Windows share
# /mnt/windows: Local mount point on Linux
# -o: Mount options
sudo mount -t cifs //<share_ip>/<share_name> /mnt/windows -o username=windowsuser,password=secret123,domain=WORKGROUP

# Confirm it worked
ls /mnt/windows
# Confirm from SMB Protocol browser
smbclient -L //<share_ip> -U <share_username>

# !!!!! NO PERSISTENCE. SEE BELOW `etc/fstab` FOR PERSISTENCE !!!!!
```

- - -
# 2. Add remotely mounted file to /etc/fstab

**`/etc/fstab`** = File System Table  
It’s a config file that tells Linux what filesystems to mount **automatically at boot**.

- Local partitions
- Swap partitions
- Removable media
- Remote network shares (like Windows SMB/CIFS)

If you manually mounted a share with `mount -t cifs`, `/etc/fstab` is how you make that **permanent**.

```bash
# Create a credentials file (stealthier than hardcoding passwords in fstab)
sudo nano /etc/smb-cred

# Contents:
#username= <A Windows user account that has access to the share>
#password= <That user’s Windows password>
#domain= <Use `WORKGROUP` (default), `.` (for local accounts), or actual domain name if joined to a domain>

# Secure it:
sudo chmod 600 /etc/smb-cred

# Edit `/etc/fstab`
sudo nano /etc/fstab

# //192.168.1.50/Loot: IP and share name
# /mnt/windows: Local mount point on Linux
# cifs: Links Linux `mount` to Windows share
# credentials=/etc/smb-cred: Points to file containing creds
# iocharset=utf8: Encoding to prevent issues with special characters
# vers=3.0: Specifies SMB version
# nofail = continue booting even if mount fails
# x-systemd.automount = defers mounting until folder accessed
# uid=1000,gid=1000: Make the mounted files owned by your normal user, instead of root.
# 0 0: First `0` = Don't include this FS in dump backup utility. Second `0` = Don't run fsck on boot for this FS
//192.168.1.50/Loot /mnt/windows cifs credentials=/etc/smb-cred,vers=3.0,iocharset=utf8,nofail,x-systemd.automount,uid=1000,gid=1000 0 0

# Creds in the clear
//192.168.1.100/loot /mnt/loot cifs username=foo,password=bar,vers=3.0,nofail,x-systemd.automount 0 0

# "Every time this system boots, reach out to `192.168.1.50`, authenticate using `/etc/smb-cred`, and mount the `Loot` share to `/mnt/windows`, making sure I can read/write to it as my normal user—and do it silently and automatically."

# Apply without reboot
sudo mount -a
```

- - -
# 3. How to mount ISO with one-liner `for` loop

```bash
for iso in $(find / -type f -name "*.iso" 2>/dev/null | head -n 1); do sudo mkdir -p /mnt/iso && sudo mount -o loop "$iso" /mnt/iso && echo "Mounted $iso to /mnt/iso"; break; done
```

| Part                                 | What It Does                                                  |
|--------------------------------------|---------------------------------------------------------------|
| `find / -type f -name "*.iso"`       | Search entire system for ISO files                            |
| `2>/dev/null`                        | Suppress permission-denied errors from `find`                 |
| `head -n 1`                          | Take the first ISO found (limit to 1 result)                  |
| `for iso in $(...)`                  | Iterate once over the found ISO path                          |
| `sudo mkdir -p /mnt/iso`             | Create the mount point `/mnt/iso` if it doesn't already exist |
| `sudo mount -o loop "$iso" /mnt/iso` | Mount the ISO file using the loopback device                  |
| `echo "Mounted $iso to /mnt/iso"`    | Print a confirmation message showing which ISO was mounted    |
| `break`                              | Exit loop after mounting the first ISO                        |
- - -
# 4. How to mount ISO manually

```bash
sudo mkdir -p /mnt/iso
sudo mount -o loop /home/kali/Downloads/example.iso /mnt/iso
ls /mnt/iso
```

- - -
# 5. parted and gparted

- `parted` → CLI → Partitioning disks via CLI
- `gparted` → GUI 
- Both tools enable the following
  - Create/delete/resize partitions
  - Change partition types (ext4, FAT32, etc.)
  - Set boot flags
  - Wipe or clone disks
- Use cases
  - Installing OS's → Create partitions (e.g., /, /home, /swap)
  - After resizing a VM disk → Grow partition to use extra space
  - Dual-boot → Add/resize windows/linux partitions
  - Disk Recovery → Check partition table integrity, recover deleted partitions
  - Secure wipe → Overwrite and delete partitions permanently 

- - -

# 6. lsblk - tree view of all disks and partitions

- - -

# 7. df -h → disk free (Human-Readable)

- - -

# 8. fsck (File System Consistency Check)

- Scans and repairs corrupted file systems, similar to `chkdsk` on Windows
- Use cases
  - System crash/hard shutdown → Ensure no corruption 
  - Disk mounting fails at boot → `fsck` can fix superblocks/inode issues
  - Never run on mounted systems

```bash
# View disks
lsblk

# Unmount target
sudo umount /dev/sdb1

# Run filesystem check and automatically fix detected problems (-y)
sudo fsck -y /dev/sdb1
```
- - -
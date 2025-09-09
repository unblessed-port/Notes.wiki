- - -
# 1. List Users

```bash
cut -d: -f1 /etc/passwd
```

---
# 2. List Groups

```bash
cut -d: -f1 /etc/group

# View current groups for a user
groups <User_Name>
```

---
# 3. List Shares (if using Samba)

```bash
testparm -s
```

- - -
# 4. Create a Share (Samba)

```bash
sudo nano /etc/samba/smb.conf
```

Then append:

```ini
[MyShare]
   path = /srv/samba/myshare
   browseable = yes
   read only = no
   guest ok = yes
```

then:

```bash
sudo mkdir -p /srv/samba/myshare
sudo chown nobody:nogroup /srv/samba/myshare
sudo systemctl restart smbd
```

- - -
# 5. Create a Group

```bash
sudo groupadd <group_name>
```

- - -
# 6. Create a User / Change Password

```bash
# -m = Creates a home directory
# -G = Adds users to a group
sudo useradd -m -G <group> <User_Name>

# Change Password
sudo passwd <User_Name>

# Use that account
su - <User_name>
```

- - -
# 7. Give User Root Privileges

```bash
# Move users between groups (use only 1)
sudo usermod -aG sudo <User_Name>

# The below makes an actual 2nd root
sudo useradd -u 0 -o -g 0 -M -N hackerroot
```

- `-u 0` — Sets UID to 0 (this is _the_ root user’s ID)
- `-o` — Allows non-unique UID (required since UID 0 already exists)
- `-g 0` — Primary group is GID 0 (typically the `root` group)
- `-M` — Don’t create a home directory
- `-N` — Don’t create a group with the same name as the user

- - -
# 8. chroot - change root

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
# 9. Change Ownership `chown` and Change Permissions `chmod`

## 9.1 `chown`

```bash
# Change ownership of a single file:
sudo chown alice file.txt

# Change both owner and group:
sudo chown alice:developers file.txt

# Recursively change ownership for a directory and everything in it:
sudo chown -R bob:admin /opt/toolkit/
```

## 9.2 `chmod`

### 9.2.1 File Permission Breakdown (Numeric Mode)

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

```bash
# Syntax
chmod [OPTIONS] <permissions> <target>

# Full access to owner, read/execute to others
chmod 755 script.sh

# Only owner can execute
chmod 700 script.sh

chmod u+x file.sh      # Add execute to user (owner)
chmod go-w file.txt    # Remove write from group and others
chmod a+r config.ini   # Add read to all (user/group/others)
```
- - -
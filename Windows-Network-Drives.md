- - -
# 1. How to make and map a network drive via PowerShell

## 1.1 Create the network share (e.g., `\\<IP address>\loot`)

```powershell
# Create the folder for it first
New-Item -ItemType Directory -Path "C:\loot"

# Create network share like: \\<IP address>\loot
New-SmbShare -Name "loot" -Path "C:\loot" -FullAccess "Everyone"
```

**Flags**
- `-Name` → Share name clients will see
- `-Path` → Local folder to share
- `-FullAccess` → Grant full access permissions to listed principal(s)

## 1.2 Get the IP address

```powershell
# Get IP Address
ipconfig
```

## 1.3 Map the network drive

```powershell
# Map the Network Drive
# -Name: Drive letter
# -PSProvider FileSystem: Maps a filesystem path
# -Root: UNC path to the share
# -Persist:  Keeps the mapping across reboots
New-PSDrive -Name "Z" -PSProvider FileSystem -Root "\\xxx.xxx.xxx.xxx\loot" -Persist
```

- - -
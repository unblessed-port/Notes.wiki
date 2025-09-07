- - -
# 1. `dir` (Find a file)

```powershell
# Syntax
dir [path] /s /b | findstr [filename]

# dir: like `ls`
# [path]: starting directory (e.g., C:\ or C:\Users\John\Documents)
# /s: search subdirectories recursively
# /b: bare format (just full paths, no header/size)
# findstr: filter results by filename or pattern (e.g., report.txt)
dir C:\ /s /b | findstr report.txt
```

- - -
# 2. `type` (Read a file)

```powershell
# Syntax
type [file]

# In PowerShell, `type` is an alias for Get-Content.
# Without quotes, 'File one.txt' is parsed as two separate tokens.
# Use quotes to read files with spaces in the name:
type "Notes.txt"
```

- - -
# 3. `echo` (Create a file)

```powershell
# Syntax
echo [text] > [file]

# Overwrites the file; use >> to append instead.
echo "Hello World" > C:\Users\John\Newfile.txt
```

- - -
# 4. `net user` (List Users)

```powershell
net user
```

- - -
# 5. `net localgroup` (List Groups)

```powershell
net localgroup
```

- - -
# 6. `net share` (List Shares)

```powershell
net share
```

- - -
# 7. `net share` (Create a Share)

```powershell
# Syntax
net share [sharename]=[path] /grant:[user],[permissions]
# /grant:USER,PERM → grant permissions (READ | CHANGE | FULL)
net share MyDocs=C:\Users\John\Documents /grant:John,FULL
```

- - -
# 8. `net localgroup` (Create a Group)

```powershell
# Syntax
net localgroup [groupname] /add

net localgroup Developers /add
```

- - -
# 9. `net user` (Create a User)

```powershell
# Syntax
net user [username] [password] /add

# Note: This sets a plaintext password; ensure policy/complexity is met.
net user jackhunter P@ssw0rd /add
```

- - -

# 10. `net localgroup` (Add a User to a Group)

```powershell
# Syntax
net localgroup [groupname] [username] /add

net localgroup Devs alice /add
```

- - -
# 11. `nbtstat` - NetBIOS over TCP/IP Stats

```cmd
# To display the NetBIOS name table of the remote computer assigned the IP address of _10.0.0.99_, type:

nbtstat /A 10.0.0.99

# To display the NetBIOS name table of the local computer:

nbtstat /n
```

- - -
# 12. `ipconfig` - Network Configuration

```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /flushdns
ipconfig /displaydns
```

- - -
# 13. `getmac` - View MAC Addresses

```cmd
getmac /v /fo list
```

- - -
# 14. `tracert` - Trace Route to Host

```cmd
tracert 8.8.8.8
```

- - -
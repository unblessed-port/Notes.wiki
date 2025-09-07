- - -
# 1. Via CMD

```powershell
tasklist

# Where is a process running from?
# wmic is deprecated on newer Windows, but still commonly available
wmic process where "name='notepad.exe'" get ExecutablePath,ProcessId

# Kill by name
taskkill /IM notepad.exe

# Kill by PID
taskkill /PID 10284

# Force kill
taskkill /F /IM notepad.exe
```

- - -
# 2. Via PowerShell

```powershell
Get-Process

# Where is a process running from?
Get-Process notepad | Select-Object Path,Id,ProcessName

# Kill a Running Process
# -Name: matches a process name (without .exe)
Stop-Process -Name "notepad"

# Kill by PID and force kill
# -Id: target PID
# -Force: terminate ungracefully if needed
Stop-Process -Id 3344 -Force
```

- - -
# 3. System Info

```powershell
# For CMD
systeminfo

# PowerShell
Get-ComputerInfo
```

- - -
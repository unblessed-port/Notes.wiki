- - -
# 1. GUI

### Steps:
- Press `Win + R` → type `eventvwr.msc` → press Enter
- Navigate to: `Event Viewer (Local)` → `Windows Logs`

You’ll see the five main log categories:

1. **Application** → Logs from **user-mode apps** like browsers, Office, etc.
2. **Security** → Logs security-related events like **logon attempts**, **privilege use**, and **audit policy changes** (this is where Event IDs like 4624, 4625, 4672 live)
3. **Setup** → Tracks **installation** and **setup** events (e.g., during updates or OS deployment)
4. **System** → Logs from **core OS services** (drivers, system components, etc.)
5. **Forwarded Events** → Events **collected from other machines** via event subscriptions

- - -
# 2. PowerShell

```powershell
# Basic
# Get-EventLog: Retrieves Windows event logs
# -LogName: Which log (e.g., System, Application)
# -Newest 10: Get the 10 most recent entries
Get-EventLog -LogName System -Newest 10
```

- - -

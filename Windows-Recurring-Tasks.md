- - -
# 1. Schedule a recurring task via PowerShell

```powershell
# Create an action that launches Notepad
$Action = New-ScheduledTaskAction -Execute "notepad.exe"

# Create a trigger that runs daily at 10:00 AM
$Trigger = New-ScheduledTaskTrigger -Daily -At 10:00AM

# Register the task
Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "OpenNotepadDaily" -Description "Opens Notepad every day at 10AM" -RunLevel Highest
```

**Flags explained**

- `New-ScheduledTaskAction`
  - `-Execute "notepad.exe"` → program or script to run (full path optional if in PATH)
- `New-ScheduledTaskTrigger`
  - `-Daily` → schedule repeats every day
  - `-At 10:00AM` → local time to run
- `Register-ScheduledTask`
  - `-Action $Action` → the action object you created
  - `-Trigger $Trigger` → the trigger object you created
  - `-TaskName "OpenNotepadDaily"` → friendly name of the task
  - `-Description "..."` → metadata description
  - `-RunLevel Highest` → run with highest privileges (admin context if available)

**Notes**

- Run PowerShell **as Administrator** to use `-RunLevel Highest` successfully.
- Useful follow-ups (optional):
  - `Get-ScheduledTask -TaskName "OpenNotepadDaily"` → view the task
  - `Start-ScheduledTask -TaskName "OpenNotepadDaily"` → test run now
  - `Unregister-ScheduledTask -TaskName "OpenNotepadDaily" -Confirm:$false` → remove task

- - -

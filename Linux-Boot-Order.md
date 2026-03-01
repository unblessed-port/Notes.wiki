- - -
# 1. GRUB – Grand Unified Bootloader

* Boot menu that controls what OS or kernel version loads first when you power on a Linux system.

## 1.1 Inspect GRUB menu entries

```bash
grep menuentry /boot/grub/grub.cfg
```

**Sample output:**
```bash
menuentry 'Ubuntu' --class ubuntu ...
menuentry 'Advanced options for Ubuntu' ...
menuentry 'Windows Boot Manager (on /dev/sda1)' ...
```

Each subsequent `menuentry` is 0,1,2 etc.  
**Note:** GRUB menu entries are zero-indexed.

## 1.2 Edit the GRUB default entry

```bash
sudo nano /etc/default/grub
```

```bash
# Change to desired value
GRUB_DEFAULT=0
```
## 1.3 Update GRUB

```bash
sudo update-grub
```
## 1.4 Restart

```bash
sudo reboot
```

- - -
# 2. crontab

## 2.1 View/Edit Crontab

```bash
crontab -e

# Run script at boot
# Script must be executable (chmod +x script.sh)
# Use full paths
@reboot /path/to/script.sh

# Every day at 02:00 AM
0 2 * * * /path/to/script.sh

# View scheduled Cron jobs
crontab -l          # Current user
sudo crontab -l     # Root user
```

## 2.2 Crontab Format Reference for set intervals

| Field     | Meaning                 |
|----------:|-------------------------|
| `minute`  | 0–59                    |
| `hour`    | 0–23                    |
| `day`     | 1–31 (day of the month) |
| `month`   | 1–12                    |
| `weekday` | 0–7 (0 and 7 = Sunday)  |
## 2.3 Special Time Macros (Alternatives to Full 5-Field Format)

| Keyword    | Equivalent Crontab | Meaning                                  |
|------------|--------------------|------------------------------------------|
| `@reboot`  | –                  | Run once, at system startup              |
| `@hourly`  | `0 * * * *`        | Run at the beginning of every hour       |
| `@daily`   | `0 0 * * *`        | Run once per day at midnight             |
| `@weekly`  | `0 0 * * 0`        | Run every Sunday at midnight             |
| `@monthly` | `0 0 1 * *`        | Run at midnight on the 1st of the month  |
| `@yearly`  | `0 0 1 1 *`        | Run once a year at midnight on January 1 |

##  Common Real-World Cron Examples

# 1) Run a backup every day at 01:30 AM  
```bash
30 1 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

- `30` → minute 30
- `1` → hour 01 (1 AM)
- `* * *` → every day, month, weekday
- `>>` → append stdout to log
- `2>&1` → redirect stderr to same log
---

# 2) Check disk usage every 10 minutes  
```bash
*/10 * * * * /usr/bin/df -h > /tmp/diskcheck.txt
```

- `*/10` → every 10 minutes
- `* * * *` → every hour/day/month/weekday
- Overwrites output each run

---

# 3) Restart a service every Sunday at 03:00 AM  
```bash
0 3 * * 0 /usr/bin/systemctl restart nginx

```

- `0` → minute 0
- `3` → 3 AM
- `* *` → every day/month
- `0` → Sunday

---

# 4) Run a network scan on the 1st of every month at 04:15 AM  
```bash
15 4 1 * * /usr/bin/nmap -sn 10.10.10.0/24 -oN /var/log/monthly_scan.txt
```

- `15` → minute 15
- `4` → 4 AM
- `1` → first day of month
- `* *` → every month, any weekday

---

# 5) Run a script every weekday at 08:00 AM  
```bash
0 8 * * 1-5 /home/user/scripts/morning_check.sh
```

- `0` → minute 0
- `8` → 8 AM
- `* *` → every day/month
- `1-5` → Monday–Friday

---

### Optional (Red Team Awareness Example)

# Run payload every 5 minutes (suspicious persistence pattern)  
```bash
*/5 * * * * /tmp/.cache/.hidden_script.sh
```

This is a classic persistence pattern:

- Short interval
- Hidden path
- Often no logging

## 2.4 Red Team: cron persistence implications

- **User vs. root context:** `crontab -e` edits the *current* user’s crontab; `sudo crontab -e` persists as root (higher privileges/impact).
- **System-wide cron:** `/etc/crontab` and files in `/etc/cron.d/` can be used for persistence with explicit user fields; review permissions and ownership.
- **Full paths & environment:** Cron runs with a minimal environment. Use absolute paths in commands and shebangs in scripts to reduce detection through failures.
- **Logging & artifacts:** Output/errors can be redirected (e.g., `>> /var/log/cron.log 2>&1`). Investigators will check these; know where your jobs log.
- **Discovery/Audit:** Enumerate with `crontab -l`, `sudo crontab -l`, and list `/etc/crontab`, `/etc/cron.d/*`, `/var/spool/cron/*`. Distinguish benign maintenance from malicious persistence.
- **Operational caution:** Use only in a lab you control; production use without authorization is detectable and unethical.
- - -
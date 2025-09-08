- - -
# 1. journalctl - systemd's logging utility

It queries and displays logs from the systemd journal service (**reads, not writes**).

```bash
journalctl -p err -b
```

- `-p` → sets priority level of logs to display (`err` in this case)
- `-b` → shows current boot only
- `-f` → Follow mode (Continuously streams new log entries in real time)
- `-r` → Reverse order (Shows most recent logs first)  

Priority levels (names and numbers):

0. emerg (0): System is unusable  
1. alert (1): Immediate action required  
2. crit (2): Critical conditions  
3. err (3): Error conditions  
4. warning (4)  
5. notice (5)  
6. info (6)  
7. debug (7)
- - -
# 2. dmesg - prints kernel ring buffer

```bash
dmesg
```

- Hardware events such as:
	  - Driver loading/unloading
	  - USB connections
- **Red Team**
	  - Can show if kernel modules failed
	  - Can show unauthorized USB

- - -
# 3. syslog - general-purpose logging of system-wide ***non-kernel events*** logs

- `/var/log/syslog`
- cron jobs
- services
- networking events
- **Red Team**
	- Catch-all: mistyped `sudo`, failed scripts, or suspicious startup actions will print here

- - -
# 4. wtmp - records logins, logouts, reboots, and session changes

```bash
last
```

- `/var/log/wtmp`
- **Red Team**
  - Who was logged in and when?
  - Delete or tamper with this to hide

- - -
# 5. btmp - records failed login attempts

```bash
lastb
```

- `/var/log/btmp`
- **Red Team**
  - Will record brute-force

- - -
# 6. auth.log - authentication log

*  var/log/auth.log
* Tracks
	* sudo usage
	* ssh logins
	* PAM (pluggable authentication modules-underlying framework that controls all authentication on linux systems) authentication events
	* User creation/deletion
* Red Team
	* Heavily watched
	* All escalation events print here - avoid triggering
- - -
# 7. Remote Logging with `rsyslog`

## 7.1 Overview

- Default syslog daemon on most modern Linux systems.
- Uses **UDP 514** or **TCP 514** for remote log transmission.
- Can forward all logs, or just specific ones.

## 7.2 Configure the receiver (Server)

### 7.2.1 Edit `/etc/rsyslog.conf` or `/etc/rsyslog.d/remote.conf` and add/uncomment:

```bash
# Enable UDP reception
module(load="imudp")
input(type="imudp" port="514")

# Enable TCP reception
module(load="imtcp")
input(type="imtcp" port="514")
```

### 7.2.2 Restart and verify

```bash
# Restart service
sudo systemctl restart rsyslog

# Verify it works after setting up Client
sudo tail -f /var/log/syslog
```

## 7.3 Configure the Log Sender (Client)

### 7.3.1 Edit `/etc/rsyslog.conf` or create `/etc/rsyslog.d/50-default.conf`

```bash
# At the bottom under rules add:
# Option A: Send all logs (UDP)
*.* @192.168.1.50:514

# Option B: Send all logs (TCP)
*.* @@192.168.1.50:514

# Optional - only forward specific log types:
authpriv.* @192.168.1.50:514

# Single `@` = UDP
# Double `@@` = TCP
```

### 7.3.2 Restart client rsyslog

```bash
sudo systemctl restart rsyslog
```
- - -
- - -
# 1. Nmap Cheat Sheet

## 1.1 Operator Mindset (Why this matters)
- Pick probes that the **network will allow** (ICMP vs TCP/UDP), not just what’s “thorough”.
- Separate **reachability** (host discovery) from **service visibility** (ports/services).
- Control **noise** (timing, discovery, scripts) to avoid alerting.
- Validate **NAT/MASQ** behavior: do downstream logs show your gateway’s IP or your host?
- - -
## 1.2 Basic Scanning
| Action              | Command                    | Description                            |
|---------------------|----------------------------|----------------------------------------|
| Scan single host    | `nmap <target>`            | Basic scan of a target IP or hostname. |
| Scan multiple hosts | `nmap <target1> <target2>` | Scan several hosts.                    |
| Scan subnet         | `nmap <network>/24`        | Scan an entire subnet.                 |
| Scan from file      | `nmap -iL <list.txt>`      | Scan hosts listed in a file.           |
- - -
## 1.3 Port Scanning
| Action            | Command                    | Description                 |
|-------------------|----------------------------|-----------------------------|
| Scan specific port| `nmap -p 80 <target>`      | Scan only port 80.          |
| Scan port range   | `nmap -p 1-1000 <target>`  | Scan ports 1 through 1000.  |
| Scan all ports    | `nmap -p- <target>`        | Scan all 65,535 ports.      |
| Fast scan         | `nmap -F <target>`         | Scan top 100 ports quickly. |
- - -
## 1.4 Service and Version Detection
| Action            | Command            | Description                                                         |
|-------------------|--------------------|---------------------------------------------------------------------|
| Service detection | `nmap -sV <target>`| Detect service versions.                                            |
| Aggressive scan   | `nmap -A <target>` | OS detect, version detect, script scan, traceroute.                 |
| OS detection      | `nmap -O <target>` | Detect target OS.                                                   |
| Script scan       | `nmap -sC <target>`| Run default scripts (`-sC` ≈ `--script=default`).                   |
- - -
## 1.5 Host Discovery
| Action               | Command               | Description                                         |
|----------------------|-----------------------|-----------------------------------------------------|
| Ping scan            | `nmap -sn <target>`   | Discover live hosts only (no port scan).            |
| ARP scan (local)     | `nmap -PR <target>`   | ARP discovery on LAN only (not routed).             |
| Disable ping         | `nmap -Pn <target>`   | Treat hosts as online; **skip host discovery**.     |
- - -
## 1.6 Stealth & Evasion
| Action             | Command                            | Description                                                                |
| ------------------ | ---------------------------------- | -------------------------------------------------------------------------- |
| SYN scan (stealth) | `nmap -sS <target>`                | Stealthier TCP SYN scan than full connect.                                 |
| UDP scan           | `nmap -sU <target>`                | Scan UDP ports.                                                            |
| Fragment packets   | `nmap -f <target>`                 | Fragment packets (rarely effective vs modern IDS/IPS).                     |
| Spoof IP           | `nmap -S <spoofIP> <target>`       | Spoof source IP (requires asymmetric routing considerations).              |
| Decoys             | `nmap -D RND:10 <target>`          | Add 10 random decoys (log noise; doesn’t hide you from careful forensics). |
| Set timing         | `nmap -T4 <target>`                | Scan speed (T0 to T5).                                                     |
| Randomize hosts    | `nmap --randomize-hosts <targets>` | Randomize host order.                                                      |
- - -
## 1.7 Vulnerability & NSE Scripts
| Action             | Command                              | Description                      |
|--------------------|---------------------------------------|----------------------------------|
| Default scripts    | `nmap -sC <target>`                  | Run default NSE scripts.         |
| Specific script    | `nmap --script=<script> <target>`    | Run a specific NSE script.       |
| Vulnerability category | `nmap --script vuln <target>`    | Run all vuln-related scripts.    |
| List scripts       | `ls /usr/share/nmap/scripts/`        | Show installed NSE scripts.      |
- - -
## 1.8 Output & Reporting
| Action             | Command                                 | Description                          |
| ------------------ | --------------------------------------- | ------------------------------------ |
| Save normal output | `nmap -oN output.txt <target>`          | Human-readable file.                 |
| Save XML           | `nmap -oX output.xml <target>`          | XML-formatted results.               |
| Save grepable      | `nmap -oG output.grep <target>`         | For use in scripts.                  |
| Save all formats   | `nmap -oA scanbasename <target>`        | Write `scanbasename.nmap/xml/gnmap`. |
| View + save        | ``nmap -sV <target> \| tee output.txt`` | Save + see output live.              |
| Verbose            | `nmap -v <target>`                      | Increase output detail.              |
- - -
## 1.9 Output Interpretation

**Example output:**
```
PORT     STATE    SERVICE     VERSION
22/tcp   open     ssh         OpenSSH 7.4
80/tcp   open     http        Apache httpd 2.4.29
```

| Field     | Meaning                                    |
|-----------|---------------------------------------------|
| `PORT`    | Port number and protocol                    |
| `STATE`   | `open` / `closed` / `filtered`              |
| `SERVICE` | Guessed service name                        |
| `VERSION` | Service banner/version if detected with `-sV` |
**States:**
- `open`: Application is accepting connections  
- `closed`: No application is listening  
- `filtered`: Packet was dropped (likely by firewall)

- - -
## 1.10 Root Privileges & Fallbacks

**Sudo recommended for:**
- `-sS` (SYN scan)  
- `-O` (OS detection)  
- `-A` (Aggressive scan)  
- `-sU` (UDP scan)  

If run without root, Nmap may **fall back** (e.g., `-sS` → `-sT`), which is less stealthy/effective.
- - -
## 1.11 Examples

```bash
# Thorough host scan (assumes ICMP filtered)
# -sS: SYN scan
# -sV: Service version detection
# -Pn: Skip host discovery (assume up)
nmap -sS -sV -Pn 10.0.0.5

# See all open ports below 1000
# -p 1-1000: Scan ports 1 through 1000
nmap -p 1-1000 10.0.0.5

# SMB enumeration scripts
# --script smb-enum-shares,smb-enum-users: Target SMB share/user enum
# -p 445: Limit to SMB port
nmap --script smb-enum-shares,smb-enum-users -p 445 <target>

# SMB vulnerability sweep
# --script smb-vuln*: Run all scripts matching 'smb-vuln'
nmap --script smb-vuln* 10.0.0.5

# Ping sweep / host discovery on a subnet (no port scan)
# -sn: Host discovery only
nmap -sn 192.168.1.0/24

# UDP-focused check for DNS (53) and SNMP (161)
# -sU: UDP scan
# -p 53,161: Specific UDP ports
nmap -sU -p 53,161 10.0.0.10

# Fast & wide baseline with saved outputs (all formats)
# sudo: raw packets for SYN/UDP
# -sS: SYN scan
# -sV: service versions
# -p-: all TCP ports
# --min-rate 2000: try to send at least 2000 packets/sec (tune to your network)
# -T4: faster timing template
# -oA baseline: write .nmap, .xml, .gnmap
sudo nmap -sS -sV -p- --min-rate 2000 -T4 -oA baseline 10.10.10.1
```

- - -
## 1.12 Useful Options
| Option              | Description                           |
| ------------------- | ------------------------------------- |
| `-sS`               | TCP SYN (stealth) scan                |
| `-sT`               | TCP connect scan                      |
| `-sU`               | UDP scan                              |
| `-sV`               | Service version detection             |
| `-O`                | OS detection                          |
| `-A`                | Aggressive scan                       |
| `-Pn`               | No ping (skip host discovery)         |
| `-T0..5`            | Timing (0=paranoid, 5=insane)         |
| `-v`, `-vv`         | Verbose levels                        |
| `-oN`, `-oX`, `-oG` | Output formats                        |
| `-oA <base>`        | Save all three output formats at once |
## 1.13 Timing Template Levels

| Level | Name           | Speed     | Use Case                                    |
| ----- | -------------- | --------- | ------------------------------------------- |
| T0    | **Paranoid**   | Very slow | IDS evasion (very stealthy)                 |
| T1    | **Sneaky**     | Slow      | IDS evasion                                 |
| T2    | **Polite**     | Moderate  | Minimize bandwidth                          |
| T3    | **Normal**     | Default   | Standard scanning                           |
| T4    | **Aggressive** | Fast      | **CTFs, lab work, non-production scanning** |
| T5    | **Insane**     | Very fast | LAN scans, unstable                         |
- - -
# 2. NMAP Order Cheat Sheet

## 2.1 Host Discovery (Ping Sweep)

```bash
nmap -sn 192.168.5.0/24
# Adding '-oA host_discovery' would create save file with output

# If ICMP is blocked, try `-PR` ARP scan
nmap -sn -PR 192.168.5.0/24

# Use TCP STN/ACK Probes, if hosts responds, it's there
nmap -sn -PS22,80,443 192.168.5.0/24
```
## 2.2 Quick Top Ports on All Discovered Hosts

```bash
# IP's are example outputs from Step 1
nmap -T4 -F 192.168.5.10 192.168.5.12 192.168.5.22

# Adding '-oA topports' would create save file with output
```
## 2.3 Full TCP Scan (Stealth)

Perform the below on interesting hosts found in step 2 above.

```bash
nmap -sS -p- -T4 --open 192.168.5.12

# Adding `-oA fulltcp` would create save file with output
```
## 2.4 Service + Script Scan

Perform only on ports found open in prior scans.

```bash
# -p22,80,445 are open ports found earlier on 192.168.5.12
nmap -sV -sC -T4 -p22,80,445 192.168.5.12

# Adding `-oA svcscan` would create a save file with output
```
## 2.5 UDP Top 50 Ports (Optional, use if TCP is closed)

```bash
nmap -sU --top-ports 50 -T3 192.168.5.12

# Adding `-oA udpscan` would create a save file with output
```
## 2.6 Vuln Scripts

Perform only on ports found open in prior scans

```bash
nmap --script vuln -p445,3389 -T4 192.168.5.12

# Adding ` -oA vulnscan` would create a save file with output
```
## 2.7 In a rush?

```bash
# Ping sweep
nmap -sn <subnet>
nmap -sS -sV -p- -T4 <Each host>
```
- - -
# 1. Overview

### 1.1 What is `iptables`?

`iptables` is the built-in firewall for most Linux systems. It uses **rules** to **filter** or **manipulate** network traffic. It's built around **tables**, and the most common table is `filter`.
### 1.2 The 3 main built-in chains in the `filter` table:

 The _filter_ table: This is the default and perhaps the most widely used table. It is used to make decisions about whether a packet should be allowed to reach its destination.

| Chain     | What it does                                               |
| --------- | ---------------------------------------------------------- |
| `INPUT`   | Filters traffic **going into the box itself**              |
| `FORWARD` | Filters traffic **going _through_ the box** (i.e., routed) |
| `OUTPUT`  | Filters traffic **originating from the box**               |
### 1.3 Other Tables

- The _mangle_ table: This table allows you to alter packet headers in various ways, such as changing TTL values.
	- Built-in Chains
		- `PREROUTING`, `OUTPUT`, `POSTROUTING`

- The _nat_ table: This table allows you to route packets to different hosts on NAT (Network Address Translation) networks by changing the source and destination addresses of packets. It is often used to allow access to services that can’t be accessed directly, because they’re on a NAT network.
	- Built-in Chains
		- `PREROUTING`, `OUTPUT`, `INPUT`, `FORWARD`, `POSTROUTING`

- The _raw_ table: iptables is a stateful firewall, which means that packets are inspected with respect to their “state”. (For example, a packet could be part of a new connection, or it could be part of an existing connection.) The _raw_ table allows you to work with packets before the kernel starts tracking its state. In addition, you can also exempt certain packets from the state-tracking machinery.
	- Built-in Chains
		- `PREROUTING`, `OUTPUT`

### 1.4 Basic Terminology

- **ACCEPT**: Let the traffic through
- **DROP**: Silently discard it
- **REJECT**: Block and notify sender
- **LOG**: Just log it (doesn’t stop it)
#### 1.4.1  Connection Tracking States

This refers to the **connection tracking states** used by iptables when you do things like:

```bash
-m conntrack --ctstate <STATE>

# Example
-m conntrack --ctstate ESTABLISHED,RELATED
```

The firewall tracks the **state** of every connection and puts packets into one of four categories:

```sql
NEW           --> First packet of a new connection
ESTABLISHED   --> Ongoing two-way traffic
RELATED       --> Traffic spawned by an existing connection (e.g., FTP data)
INVALID       --> Broken, spoofed, or corrupted traffic
```
### 1.5 Syntax Overview

```bash
sudo iptables -A <CHAIN> -p <PROTOCOL> --dport <PORT> -j <ACTION>

# Common mistake:
# INPUT rules filter packets *entering the system* from the network
# OUTPUT rules filter packets *leaving the system* to the network
# FORWARD rules filter packets *passing through* (not destined for this machine)
```

| Flag      | Meaning                                  |
| --------- | ---------------------------------------- |
| `-A`      | Append rule to a chain                   |
| `-p`      | Protocol (e.g., `tcp`, `udp`, `icmp`)    |
| `--dport` | Destination port (e.g., 22 for SSH)      |
| `-s`      | Source IP address (optional)             |
| `-d`      | Destination IP address (optional)        |
| `-j`      | Jump to action (e.g., ACCEPT, DROP, LOG) |
### 1.6 ASCII Packet Flow by Table and Chain

```lua
 # ===============================
# INCOMING PACKET PATH (From NIC)
# ===============================

            +-----------------------------+
            | [raw]      PREROUTING       |  --> (conntrack exemption)
            +-----------------------------+
                        |
            +-----------------------------+
            | [mangle]   PREROUTING       |  --> (TTL, QoS, mark)
            +-----------------------------+
                        |
            +-----------------------------+
            | [nat]      PREROUTING       |  --> (DNAT - change dest IP)
            +-----------------------------+
                        |
                        v
               +------------------+
               | Routing Decision |
               +------------------+
                /           \
       +----------------+    +-------------------+
       | Local Delivery |    | Forwarded Traffic |
       +----------------+    +-------------------+
              |                        |
     +-------------------+     +--------------------+
     | [mangle] INPUT     |     | [mangle] FORWARD   |
     +-------------------+     +--------------------+
              |                        |
     +-------------------+     +--------------------+
     | [filter] INPUT     |     | [filter] FORWARD   |
     +-------------------+     +--------------------+
              |                        |
     +-------------------+     +--------------------+
     |  Local Process     |     | [mangle] POSTROUTING |
     +-------------------+     +--------------------+
                                       |
                               +--------------------+
                               | [nat] POSTROUTING  | --> (SNAT / MASQUERADE)
                               +--------------------+
                                       |
                                 --> OUTGOING

# ==============================
# OUTGOING PACKET PATH (from OS)
# ==============================

        +--------------------+
        | Local Process      |
        +--------------------+
                  |
        +--------------------+
        | [raw] OUTPUT       |
        +--------------------+
                  |
        +--------------------+
        | [mangle] OUTPUT    |
        +--------------------+
                  |
        +--------------------+
        | [nat] OUTPUT       | --> (local DNAT)
        +--------------------+
                  |
        +--------------------+
        | [filter] OUTPUT    | --> (normal filtering)
        +--------------------+
                  |
        +--------------------+
        | [mangle] POSTROUTING |
        +--------------------+
                  |
        +--------------------+
        | [nat] POSTROUTING  | --> (SNAT / MASQUERADE)
        +--------------------+
                  |
              --> OUTGOING


```
---
## 2.  Set Default Policy to DROP (Deny All)

```bash
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT DROP # Drop everything, current console access inc.

# To maintain do:
# sudo iptables -P OUTPUT ACCEPT
```

---
## 3. Allow Key Services: SSH, HTTP, HTTPS, ICMP

```bash
# Flush everything before starting
sudo iptables -F
sudo iptables -X

# Set default DROP policies
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT DROP

# Allow loopback traffic
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A OUTPUT -o lo -j ACCEPT

# Allow return traffic for already established or related connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow outbound SSH, HTTP, HTTPS, and ICMP (NEW)
sudo iptables -A OUTPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -A OUTPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -A OUTPUT -p icmp -j ACCEPT

# Allow inbound SSH, HTTP, HTTPS, and ICMP (NEW)
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -p icmp -j ACCEPT
```

---
## 4.  Enable NAT and Masquerading (Traffic Pivoting)

### Enable IP forwarding:

```bash
# Enable IP forwarding immediately
sudo sysctl -w net.ipv4.ip_forward=1

# Set persistent config (safe edit or insert)
sudo sed -i '/^net\.ipv4\.ip_forward/ d' /etc/sysctl.conf
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf > /dev/null
sudo sysctl -p

# Remove persistence
sudo sed -i '/^net\.ipv4\.ip_forward/ d' /etc/sysctl.conf
echo "net.ipv4.ip_forward = 0" | sudo tee -a /etc/sysctl.conf > /dev/null
sudo sysctl -p
```
### Redirect Traffic Between Subnets While Masquerading Source

```bash
# Basic Syntax for MASQUERADE
iptables -t nat -A POSTROUTING -s <SOURCE_SUBNET> -j MASQUERADE

# Basic Syntax for traffic from subnet A to subnet B
sudo iptables -A FORWARD -s <SUBNET_A> -d <SUBNET_B> -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

# Basic Syntax for traffic from subnet B to subnet A
sudo iptables -A FORWARD -s <SUBNET_B> -d <SUBNET_A> -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

```bash
# Enable routing
sudo sysctl -w net.ipv4.ip_forward=1

# Masquerade traffic from subnet A going out to anywhere
sudo iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -j MASQUERADE

# Allow new + established traffic from subnet A to subnet B
sudo iptables -A FORWARD -s 192.168.1.0/24 -d 192.168.3.0/24 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

# Allow return traffic from subnet B to subnet A
sudo iptables -A FORWARD -s 192.168.3.0/24 -d 192.168.1.0/24 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

```

```bash
# The above example would also require an ip route on kali 1:
sudo ip route add 192.168.3.0/24 via 192.168.2.1
```

---
# 5. Editing `iptables`

```bash
sudo iptables -L <CHAIN_NAME> -v -n --line-numbers

# Delete rule via line number
sudo iptables -D FORWARD <LINE_NUMBER>
```

- - -
## 6.  Log Dropped Packets - **ALWAYS DO LAST**

```bash
# Logging (inline version)
sudo iptables -A INPUT -j LOG --log-prefix "DROP INPUT: " --log-level 4
sudo iptables -A OUTPUT -j LOG --log-prefix "DROP OUTPUT: " --log-level 4
sudo iptables -A FORWARD -j LOG --log-prefix "DROP FORWARD: " --log-level 4
```

```bash
# To view the above on Kali at least
sudo journalctl -k | grep "DROP INPUT:"
sudo journalctl -k | grep "DROP FORWARD:"
sudo journalctl -k | grep "DROP OUTPUT:"
```
---
## 7.  Make Rules Persistent

### Ubuntu/Debian:

```bash
sudo apt install iptables-persistent
sudo netfilter-persistent save

# Reload
sudo netfilter-persistent reload

# Confirm
cat /etc/iptables/rules.v4
```
### OR (This is manual, and what `sudo netfilter-presistent save` is a wrapper for)

```bash
sudo iptables-save > /etc/iptables/rules.v4
sudo ip6tables-save > /etc/iptables/rules.v6
```

---
## 8.  Flush and Reset Rules

```bash
sudo iptables -F                     # Flush all rules in the 'filter' table (INPUT, FORWARD, OUTPUT)
sudo iptables -t nat -F             # Flush all rules in the 'nat' table (PREROUTING, POSTROUTING, etc.)
sudo iptables -t mangle -F          # Flush all rules in the 'mangle' table (used for QoS, TOS, etc.)
sudo iptables -t raw -F             # Flush all rules in the 'raw' table (used to exempt from connection tracking)

sudo iptables -X                    # Delete all user-defined chains in the 'filter' table
sudo iptables -t nat -X             # Delete user-defined chains in 'nat' table
sudo iptables -t mangle -X          # Delete user-defined chains in 'mangle' table
sudo iptables -t raw -X             # Delete user-defined chains in 'raw' table

sudo iptables -P INPUT ACCEPT       # Set default policy for INPUT chain to ACCEPT
sudo iptables -P FORWARD ACCEPT     # Set default policy for FORWARD chain to ACCEPT
sudo iptables -P OUTPUT ACCEPT      # Set default policy for OUTPUT chain to ACCEPT

sudo iptables -L -v -n              # Verify filter table: should show no rules and default ACCEPT
sudo iptables -t nat -L -v -n       # Verify nat table: should be clean too
```

- - -
## 9.  Flag Cheat Sheet

| Flag           | Meaning                         | Example                                  |
| -------------- | ------------------------------- | ---------------------------------------- |
| `-A`           | Append to chain                 | `-A INPUT -p tcp --dport 22 -j ACCEPT`   |
| `-I`           | Insert rule                     | `-I INPUT 1 -p tcp --dport 80 -j ACCEPT` |
| `-D`           | Delete rule                     | `-D INPUT 3`                             |
| `-P`           | Set default policy              | `-P INPUT DROP`                          |
| `-L`           | List rules                      | `iptables -L -v -n`                      |
| `-F`           | Flush rules                     | `iptables -F`                            |
| `-t`           | Specify table                   | `-t nat`                                 |
| `-X`           | Delete user-defined chains      | `iptables -X`                            |
| `-p`           | Match protocol                  | `-p tcp`, `-p icmp`                      |
| `--dport`      | Destination port                | `--dport 22`                             |
| `--sport`      | Source port                     | `--sport 22`                             |
| `-s`           | Source IP                       | `-s 192.168.1.0/24`                      |
| `-d`           | Destination IP                  | `-d 8.8.8.8`                             |
| `-i`           | Incoming interface              | `-i eth0`                                |
| `-o`           | Outgoing interface              | `-o eth1`                                |
| `-j`           | Target (ACCEPT, DROP, LOG, etc) | `-j ACCEPT`                              |
| `-m conntrack` | Match connection state          | `--ctstate ESTABLISHED,RELATED`          |

---
# Use Case Example

Make it look like kali2 is throwing:

Kali 1 (Attacker): 192.168.1.10/24, GW → 192.168.1.20

Kali 2 (Thrower): eth1=192.168.1.20/24 (to Kali 1), eth2=10.10.10.2/24 (to target net)

VM 3 (Target): 10.10.10.50/24

On kali2 enable routing + NAT

```bash
# 1) Turn on IPv4 forwarding (persist with sysctl.conf if you like)
sudo sysctl -w net.ipv4.ip_forward=1

# SNAT/MASQUERADE: make Kali1's traffic look like it comes from Kali2:eth2
sudo iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth2 -j MASQUERADE

# Forwarding policy (explicit + least privilege friendly)
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -s 192.168.1.0/24 -d 10.10.10.0/24 -j ACCEPT
# (Optional harden) default deny anything else going through the box
# sudo iptables -P FORWARD DROP

# Rewrite destination of inbound callback (arriving from target side) to Kali1:4444
sudo iptables -t nat -A PREROUTING -i eth2 -p tcp --dport 4444 \
  -j DNAT --to-destination 192.168.1.10:4444

# Permit that forwarded flow through the router
sudo iptables -A FORWARD -i eth2 -p tcp -d 192.168.1.10 --dport 4444 \
  -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
```

In Metasploit: set LHOST=10.10.10.2 and LPORT=4444.

On Kali 1, listen on 0.0.0.0:4444 (or 192.168.1.10:4444).

Kali 2 will shuttle the callback across.

On kali1 route the target subnet via kali2

```bash
# Send 10.10.10.0/24 through Kali 2
sudo ip route add 10.10.10.0/24 via 192.168.1.20
```

```bash
use exploit/multi/handler
set PAYLOAD windows/x64/meterpreter/reverse_tcp
set LHOST 0.0.0.0
set LPORT 4444
run -j
```
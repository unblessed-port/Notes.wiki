
---

## 1.  Set Default Policy to DROP (Deny All)
```bash
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
# This will drop everything, including current console access
sudo iptables -P OUTPUT DROP
# To maintain do:
sudo iptables -P OUTPUT ACCEPT
```

---

## 2. Allow Key Services: SSH, HTTP, HTTPS, ICMP
```bash
# SSH (port 22)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# HTTP (port 80)
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# HTTPS (port 443)
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# ICMP (ping)
sudo iptables -A INPUT -p icmp -j ACCEPT
```

- - -
## 3. Block All Traffic Except SSH (Port 22)

```bash
# Set default policies to DROP (deny everything by default)
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT  # allow this system to make outbound connections

# Allow incoming SSH replies and established connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow new incoming SSH connections on eth1
sudo iptables -A INPUT -i eth1 -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
```

---

## 4.  Allow Established and Related Connections (Modern Style)

```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

---

## 5.  Enable NAT and Masquerading (Traffic Pivoting)
Replace interface names and subnets with your actual values.

### Enable IP forwarding:
```bash
sudo sysctl -w net.ipv4.ip_forward=1
# Make it persisent on reboot:
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
# Turn off persistence:
sudo sed -i 's/^net\.ipv4\.ip_forward *= *.*/net.ipv4.ip_forward = 0/' /etc/sysctl.conf
```

### Masquerade outbound traffic:
```bash
sudo iptables -t nat -A POSTROUTING -s 192.168.3.0/24 -o eth1 -j MASQUERADE
```

### Aggregated? Redirect Traffic Between Subnets While Masquerading Source

```bash
# Enable IPv4 forwarding (required for routing/masquerading)
sudo sysctl -w net.ipv4.ip_forward=1

# Masquerade packets headed to the 192.168.20.0/24 subnet to look like they came from Kali 1's 192.168.20.1 IP
sudo iptables -t nat -A POSTROUTING -o eth1 -d 192.168.20.0/24 -j MASQUERADE

# Allow forwarding from subnet 192.168.10.0/24 to 192.168.20.0/24
sudo iptables -A FORWARD -i eth1 -s 192.168.10.0/24 -d 192.168.20.0/24 -j ACCEPT

# Allow return traffic from established or related connections
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```
---

## 6.  Forward Traffic Between Subnets
```bash
sudo iptables -A FORWARD -i eth0 -o eth1 -s 192.168.3.0/24 -d 192.168.1.0/24 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i eth1 -o eth0 -s 192.168.1.0/24 -d 192.168.3.0/24 -m conntrack --ctstate ESTABLISHED -j ACCEPT
```

---

## 7.  Log Dropped Packets
```bash
sudo iptables -A INPUT -m limit --limit 5/min -j LOG --log-prefix "IPTABLES DROPPED: " --log-level 7
```

---

## 8.  Make Rules Persistent

### Ubuntu/Debian:
```bash
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

### OR:
```bash
sudo iptables-save > /etc/iptables/rules.v4
```

---

## 9.  Flush and Reset Rules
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

---

## 10. Log Traffic Not Allowed Through Firewall

```bash
# Create a new logging chain
sudo iptables -N LOGGING

# Send all unmatched INPUT traffic to the LOGGING chain
sudo iptables -A INPUT -j LOGGING

# Log dropped packets (limit to 5 per minute to avoid flooding)
sudo iptables -A LOGGING -m limit --limit 5/min -j LOG --log-prefix "IPTables-Dropped: " --log-level 4

# Drop the packets after logging them
sudo iptables -A LOGGING -j DROP
```
## 11.  Flag Cheat Sheet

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
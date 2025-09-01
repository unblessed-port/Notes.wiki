# 1 IP addressing

| Action                   | Command                                    |
| ------------------------ | ------------------------------------------ |
| List all interfaces      | `ip a` or `ifconfig` or `ip link show`     |
| Bring up interface       | `sudo ip link set <iface> up`              |
| Bring down interface     | `sudo ip link set <iface> down`            |
| Add IP to interface      | `sudo ip addr add <ip>/<mask> dev <iface>` |
| Remove IP from interface | `sudo ip addr del <ip>/<mask> dev <iface>` |
| Show routes              | `ip route` or `route -n`                   |

Example:

```bash
sudo ip link set eth1 up
sudo ip addr add 192.168.10.5/24 dev eth1
```

- - -
# 2. IP Route

```bash
# Syntax
# `dev eth0` optional, specifies interface
sudo ip route add <DESTINATION_SUBNET> via <NEXT_HOP_IP> [dev <INTERFACE>]

# Example
sudo ip route add 192.168.30.0/24 via 192.168.10.2

# Remove
sudo ip route del 192.168.30.0/24
```

- - - 
# 3 `ping` (Layer 3)

- **ICMP is Layer 3 (Network Layer)**.
- It is _not_ TCP or UDP, and it does not have ports.
- It sends echo requests and listens for echo replies.
- Firewalls can block ICMP; **no reply does not prove the host is down**.

```bash
# -c 4 sends 4 echo requests
ping -c 4 192.168.1.10
```

- - -

# 3 `nmap` (TCP/UDP (Layer 4) and ICMP (Layer 3) depending on flags)

What ports are open? What services are running? Any versions vulnerable?

- `-sS` → SYN scan (stealthier than full TCP connect)
- `-sV` → Service version detection
- `-Pn` → Skip host discovery (assume host is up; useful if ICMP is blocked)

```bash
nmap -sS -sV -Pn 10.0.0.5

# See all open ports below 1000:
# -p 1-1000 → Scan port range 1 through 1000 (override default top 1000)
nmap -p 1-1000 10.0.0.5
```

If you’re routing traffic via an `iptables` NAT gateway (e.g., forwarding packets from one subnet to another), an `nmap` scan from the "masqueraded" host should look like it’s coming from the NAT box.

Use case: Verify your iptables `-j MASQUERADE` rule is functioning if the external target logs your gateway’s IP, not your host’s.

- - -

# 5 `traceroute` (ICMP, UDP, or TCP with special flags)

You can ping the host, but can’t connect to a port. Is it a firewall? Routing issue? Use `traceroute` to see where your packets die.

```bash
traceroute 10.0.0.5
```

Optional TCP mode (useful when ICMP is filtered and you care about a specific service path):

```bash
# -T use TCP SYN probes, -p destination port
sudo traceroute -T -p 443 10.0.0.5
```

Great for seeing where NAT starts. If your masquerading router is doing its job, the external target sees that system as the last hop—not the source host behind it.

- - -

# 6 `mtr` (ICMP or UDP, real-time `traceroute` + `ping`)

`traceroute` gives a snapshot. But what if packet loss is intermittent? Use `mtr` for a real-time view to find flaky links or dropping routers.

```bash
mtr 10.0.0.5

# Optional TCP mode which simulates TCP, useful if ICMP is blocked
# --tcp sends TCP SYN probes
sudo mtr --tcp 10.0.0.5
```

Same benefit as `traceroute`: validates whether your NAT gateway is successfully masking the source.

- - -

# 7 `netcat` (TCP or UDP)

Raw socket tool. Can connect to ports or listen on them.

You found port 8080 open via `nmap`. Use `netcat` to manually connect and see if it’s a web server, proxy, or custom service. Great for banner grabbing or testing shell access.

```bash
# Client Mode (banner grabbing):
# -n numeric-only IP (don't resolve DNS)
# -v verbose
nc -nv 10.0.0.5 8080

# Listener Mode:
# -l listen, -v verbose, -n numeric, -p local port
nc -lvnp 9001
```

Have one VM connect to another through a NAT gateway. Run netcat on one host and test from the other:

```bash
# Behind NAT (listener)
nc -lvnp 4444

# From attacker box (client)
nc 192.168.0.10 4444
```

Check `iptables` logs to verify NAT works. On external listener logs, source IP should match your gateway, not the internal VM.

- - -

# 8 `netstat` (Reads kernel socket and route tables)

- What services are listening?
- Any established outbound sessions (like reverse shells)?
- Hidden services?

```bash
# -t TCP, -u UDP, -l listening sockets, -n raw IPs/ports, -p process name/PID
sudo netstat -tulnp

# Established connections: -a all sockets, -n no DNS lookup, -t TCP only
netstat -ant
```

Note: `ss` is the modern replacement for many `netstat` use cases:

```bash
# Equivalent to netstat -tulnp
sudo ss -tulnp
```

Helps confirm that NAT connections are _leaving_ your box. You’ll see `ESTABLISHED` connections to external targets from high ephemeral ports (e.g., 43289 → 443).

- - -

# 9 `telnet` (netcat's primitive cousin)

- No encryption, no authentication, obsolete, can’t do UDP
- Quick/dirty banner grabber or service prober on internal networks
- Old but built-in on many legacy Linux and Windows boxes

```bash
# Basic plaintext connection to a TCP service (e.g., SMTP)
telnet 10.0.0.5 25
```

## 9.1 When You Should Use Telnet

| Use Case                            | Why Telnet Works                                                     |
|-------------------------------------|-----------------------------------------------------------------------|
| Testing if a port is open           | Immediate connection or “Connection refused” message                  |
| Manual interaction with TCP service | Raw control—great for protocols like SMTP, POP3, and HTTP             |
| Banner grabbing on minimal systems  | Lightweight tool—often available even on restricted or legacy boxes   |

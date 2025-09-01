```text
┌──────────────┐
│ 7. Application     │ ← User-facing apps and protocols
│ 6. Presentation    │ ← Data formatting, encryption
│ 5. Session         │ ← Session and connection control
│ 4. Transport       │ ← TCP/UDP, port-based delivery
│ 3. Network         │ ← IP routing and addressing
│ 2. Data Link       │ ← MAC addressing, local network frames
│ 1. Physical        │ ← Cables, radio, electrical signals
└──────────────┘
🔹 Layer 7 – Application
Purpose: User interface for network apps
Examples: HTTP, HTTPS, FTP, SSH, DNS, SMTP
Tools: curl, wget, ssh, browsers, nmap -sV

🔹 Layer 6 – Presentation
Purpose: Data encoding, compression, encryption
Examples: TLS/SSL, JPEG, PNG, ASCII
Tools: OpenSSL, certutils

🔹 Layer 5 – Session
Purpose: Establish/maintain communication sessions
Examples: NetBIOS, SMB, RPC
Tools: smbclient, rpcclient

🔹 Layer 4 – Transport
Purpose: Reliable delivery (TCP), fast delivery (UDP)
Examples: TCP, UDP, QUIC
Tools: netcat, socat, nmap, reverse shells

🔹 Layer 3 – Network
Purpose: IP addressing, routing across networks
Examples: IPv4, IPv6, ICMP, ARP
Tools: ping, traceroute, Wireshark, ip, nmap

🔹 Layer 2 – Data Link
Purpose: Frame transfer, MAC addresses
Examples: Ethernet, VLAN, ARP, PPP
Tools: macchanger, arpspoof, tcpdump, Wireshark

🔹 Layer 1 – Physical
Purpose: Bit-level transmission over physical medium
Examples: Ethernet cables, Wi-Fi radio, fiber optics
Tools: ethtool, lshw, RF tools (Aircrack-ng, Kismet)
```
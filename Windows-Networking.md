- - -
# 1. How to configure interfaces via PowerShell

```powershell
# Basic Syntax
New-NetIPAddress -InterfaceAlias "<InterfaceName>" -IPAddress <IP> -PrefixLength <CIDR> [-DefaultGateway <IP>]

# Example
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.1.100 -PrefixLength 24 -DefaultGateway 192.168.1.1
```

**Flags**
- `-InterfaceAlias` → Network adapter name (see `Get-NetAdapter`)
- `-IPAddress` → Static IPv4/IPv6 address to assign
- `-PrefixLength` → CIDR mask length (e.g., 24 → 255.255.255.0)
- `-DefaultGateway` → Default route gateway (optional)

- - -
# 2. How to configure static route via PowerShell

```powershell
# Basic Syntax
New-NetRoute -DestinationPrefix "<CIDR>" -InterfaceAlias "<InterfaceName>" -NextHop <GatewayIP>

# Find InterfaceAlias
Get-NetIPInterface

# Example
New-NetRoute -DestinationPrefix "172.16.5.0/24" -InterfaceAlias "Ethernet1" -NextHop 10.10.10.1
```

**Flags**
- `-DestinationPrefix` → Destination network/mask in CIDR (e.g., `10.1.2.0/24`)
- `-InterfaceAlias` → Adapter used to send traffic for that route
- `-NextHop` → Gateway/router IP for that route
## Delete Route

```powershell
Remove-NetRoute -DestinationPrefix "192.168.30.0/24" -InterfaceAlias "Ethernet" -NextHop 192.168.10.2
```

- - -

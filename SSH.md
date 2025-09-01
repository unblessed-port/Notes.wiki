- - -
# 1. SSH Jump / Proxy Jump

**Use case:** You can't directly access the target, but an intermediate box can.
You're bouncing **through kali2** to get to kali3.

```scss
[local]           [jump box]             [target]
Kali1 ─────SSH────▶ Kali2 ─────SSH──────▶ Kali3
        (ProxyJump)        internal only
```

```bash
# Syntax. Hosts are always placed sequentially, with final host last.
ssh -J user@kali2 user@kali3

# Example
ssh -J kali@192.168.10.2 kali2@192.168.20.3

# Example multihop
ssh -J user@host1,user@host2,user@host3 user@final_target
```

- - - 
# 2. Configure SSH Config File

**Use case:** Instead of typing all that garbage every time, define it in:

```bash
nano ~/.ssh/config
```

```ini
Host kali2
    HostName 192.168.10.2
    User kali

Host kali3
    HostName 192.168.20.3
    User kali
    ProxyJump kali2
```

```bash
# Use it
ssh kali3
```

More hops?

```ini
Host hop1
    HostName 10.0.0.1
    User user

Host hop2
    HostName 10.0.1.1
    User user
    ProxyJump hop1

Host hop3
    HostName 10.0.2.1
    User user
    ProxyJump hop2

Host final
    HostName 10.0.3.1
    User user
    ProxyJump hop3
```

```bash
# Use it
ssh final
```

- - - 
# 3. Enable SSH Forwarding

**Use Case:** Allows remote machine to access local SSH keys.

```scss
[local]           [jump box]             [target]
Kali1 ─────SSH────▶ Kali2 ─────SSH──────▶ Kali3
  (agent)         (agent forwarded)     (auth via agent)
```

```plaintext
[Kali1] ─── SSH with agent forwarding ───▶ [Kali2] ─── SSH to ───▶ [Kali3]
   │                                         │                     ▲
   │                                         │ auth request        │
   └──────────────────<──── forwarded agent <──────────────────────┘=
```

```bash
# -A Enables SSH agent forwarding
ssh -A kali@192.168.10.2

# Multi-hop example
ssh -A -J user@hop1,user@hop2,user@hop3 user@final
```

```ini
# Hop 1
Host kali2
    HostName 192.168.10.2
    User kali
    ForwardAgent yes

# Hop 2 (jumps via kali2)
Host kali3
    HostName 192.168.20.3
    User kali
    ProxyJump kali2
    ForwardAgent yes

# Hop 3 (jumps via kali3)
Host kali4
    HostName 10.0.2.5
    User kali
    ProxyJump kali3
    ForwardAgent yes

# Final target (jumps via kali4)
Host kali5
    HostName 10.0.3.5
    User kali
    ProxyJump kali4
    ForwardAgent yes
```

```bash
# Use it
ssh kali5
```

- - -
# 4.  SSH Local Forwarding

Forward a local port → remote host:port
### **Use Case:**

Access an internal web app on `kali3` (port 80) **from your own browser** on `localhost:8080`.

```bash
# Syntax
ssh -L [local_port]:[remote_host]:[remote_port] user@jumpbox

# Example
ssh -L 8080:192.168.20.3:80 kali@192.168.10.2
```

- - -
# 5. SSH Remote Forwarding

Forward a remote port → your local machine's port
### **Use Case:**

Allow someone on a remote server to access a service running on your Kali box.

```bash
# Syntax
ssh -R [remote_port]:[localhost]:[local_port] user@remotehost

# Example
ssh -R 9090:localhost:3000 kali@192.168.10.2
```

- - -
# 6. SSH to a Non-Standard Port

```bash
# Syntax
ssh -p [port] user@host

# Example
ssh -p 2222 kali@192.168.10.2
```

- - -
# 7. SSH to an IPv6 Address

```bash
# Syntax
ssh user@[IPv6]

# Example
ssh kali@[2001:db8::1]

# Example (link-local)
ssh kali@[fe80::1%eth1]
```

- - -
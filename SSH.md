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

**Local forwarding** opens a port on **your local machine** (the one initiating SSH) and tunnels that traffic to a destination only the **remote system** can reach (Forward a local port → remote host:port)

"-L open's a port on the machine **you are typing on**"

"Hey SSH, open a port on **my box**, and when I connect to it, sneak that traffic through the SSH tunnel and drop it off at a **target that only the remote system can see**."
### **Why use this?**

Because you can’t access the internal service directly — **but the system you're SSHing into can.** So you're effectively using SSH as a **secure backchannel** into a restricted network.

Access an internal web app on `kali3` (port 80) **from your own browser** on `localhost:8080`.

```bash
# Syntax
# Local = the machine where I’m typing the SSH command
# Remote = the machine I’m SSHing into
ssh -L [local_port]:[remote_host]:[remote_port] user@jumpbox

# Example
ssh -L 8080:192.168.20.50:80 user@192.168.10.1

# “On my local machine, open port `8080`. Any traffic I send to `localhost:8080` will get tunneled over SSH to **192.168.20.50:80**, which is reachable by `192.168.10.1` (the system I’m SSHing into).”
```

```css
Browser on Kali 3 → localhost:8080
                    ↓
               SSH tunnel to Kali 1
                    ↓
       Kali 1 forwards to 192.168.20.5:80
```

### **Troubleshooting**

### Problem: “Connection refused”

- Make sure web server is actually running on 192.168.20.5
- Make sure Kali 1 can ping and curl 192.168.20.5:80
- Make sure SSH tunnel is open and not blocked by a firewall

- - -
# 5. SSH Remote Forwarding

**Remote forwarding** opens a port on the **remote system** (the one you're SSHing into) that tunnels back to a port on **your local system** or another host you can reach (Forward a remote port → your local machine's port).

"-R open's a port on the machine **you are SSH’ing into**"

"Hey SSH, when someone connects to **port X** on the remote system, secretly forward that traffic back to **my system** or somewhere else."
### **Key Idea**

Can I SSH from the inside out and use that to reenter from the outside back in?
Allow someone on a remote server to access a service running on your Kali box.

```bash
# Syntax
# Local = the machine where I’m typing the SSH command
# Remote = the machine I’m SSHing into
ssh -R [remote_port]:[localhost]:[local_port] user@remotehost

# Example
# "On kali 1, open port 9090. Any connections to that will be forwarded back to port 22 on kali 3 (localhost)"
ssh -R 9090:localhost:3000 user@kali1

# From Kali 3, the next step, to SSH back into kali 1:
ssh user@localhost -p 9090
```
### **localhost**

- localhost would mean the machine you are on and sending the traffic to your loopback.
- local host can be replaced with any IP my box can reach.

```css
[Your command on Kali 3]
ssh -R 9090:localhost:22 user@Kali1

Kali 1:
    Opens port 9090
    Sends anything that hits 9090 → over SSH → to 127.0.0.1:22 on Kali 3
```
### **Troubleshooting** 

```bash
# If you want other systems to connect via this forward (not just local host)
sudo nano /etc/ssh/sshd_config

# Change
GatewayPorts yes
# Restart
sudo systemctl restart ssh
```

```css
You run this ON Kali 3:

ssh -R 9090:localhost:22 user@Kali1

Result:
   [Kali 1]:9090  ---> (tunneled via SSH) --->  [Kali 3]:22
```

```css
        [Kali 3]
           ↑
         SSH
           ↓
        [Kali 1]
         ssh user@localhost -p 9090
           ↪ forwarded to Kali 3:22
```
### **Extra Flags**

- Don't think of SSh from the perspective of "What goes where?"
- Instead:
	- “What do I want to be able to connect to... from which side? Who _can_ initiate a connection, and who _can't_?”

That question tells me whether to use:

- `-L` → _I_ can connect _out_ — and I want to pull something _in_
- `-R` → _They_ can connect _out_ — and I want to be reachable _from them_
- `-D` → I want to proxy and bounce through something (SOCKS)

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
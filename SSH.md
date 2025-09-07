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
# Regular ssh
ssh user@remote_ip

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
# Jump host definition
Host <jump-host-alias>
    HostName <jump-host-IP-or-DNS>
    User <jump-host-username>
    Port <jump-host-port>              #Optional,default is 22
    IdentityFile <path-to-private-key> #Optional, if not default

# Final destination (jumped-to target)
Host <target-alias>
    HostName <target-IP-or-DNS>
    User <target-username>
    Port <target-port>                  # Optional,default is 22
    ProxyJump <jump-host-alias>
    IdentityFile <path-to-private-key>  # Optional
```

```ini
# Example
Host jumpbox
    HostName 192.168.1.2
    User kali1

Host targetbox
    HostName 192.168.3.3
    User kali3
    ProxyJump jumpbox
```

```bash
# Use it
ssh targetbox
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

You can check if it worked by typing this on the jump host:

```bash
ssh-add -l
# If key is shown, it worked.
# If it says "Could not open a connection to your authentication agent" it did not
```
- - -
# 4.  SSH Local Forwarding

![Alt Text](https://github.com/unblessed-port/Notes/blob/46644eca904b347297308e122e865d133e5e3cec/Local%20port%201.png)

- - - 

![Alt Text](https://github.com/unblessed-port/Notes/blob/46644eca904b347297308e122e865d133e5e3cec/Local%20port%202.png)

**Local forwarding** opens a port on **your local machine** (the one initiating SSH) and tunnels that traffic to a destination only the **remote system** can reach (Forward a local port → remote host:port)

"I want to **open a port on the machine I’m on**, and secretly bounce traffic through the SSH connection, using the remote machine as a middleman, to reach something I otherwise can’t touch."

"-L open's a port on the machine **you are typing on**"
### 4.1 **Why use this?**

Because you can’t access the internal service directly — **but the system you're SSHing into can.** So you're effectively using SSH as a **secure backchannel** into a restricted network.

Access an internal web app on `kali3` (port 80) **from your own browser** on `localhost:8080`.

```bash
# Syntax
# -L = Local forwarding
# LOCAL_PORT = Port opened on the system running the command
# TARGET_IP:PORT = The real destination I want to reach (Seen from the remote machine)
# user@REMOTE_MACHINE = The system I'm SSH'ing into
ssh -L [LOCAL_PORT]:[TARGET_IP]:[TARGET_PORT] user@REMOTE_MACHINE

# Example
ssh -L 8080:192.168.20.50:80 user@192.168.10.1

# “SSH to 192.168.10.1 as user. Open local port 8080 on my machine. Forward anything I send to localhost:8080 through 192.168.10.1 into 192.168.20.50:80”

# Test it from originating machine
curl http://localhost:8080
```
### 4.2 **Troubleshooting**

### Problem: “Connection refused”

- Make sure web server is actually running on 192.168.20.5
- Make sure Kali 1 can ping and curl 192.168.20.5:80
- Make sure SSH tunnel is open and not blocked by a firewall

- - -
# 5. SSH Remote Forwarding

![Alt Text](https://github.com/unblessed-port/Notes/blob/46644eca904b347297308e122e865d133e5e3cec/Remote%20port%201.png)

- - -

![Alt Text](https://github.com/unblessed-port/Notes/blob/46644eca904b347297308e122e865d133e5e3cec/remote%20port%202.png)

**Remote forwarding** opens a port on the **remote system** (the one you're SSHing into) that tunnels back to a port on **your local system** or another host you can reach (Forward a remote port → your local machine's port).

"I want to **open a port on the machine I’m SSHing into**, and have it secretly forward traffic back to a system I can reach from the machine I’m on now.”

"-R open's a port on the machine **you are SSH’ing into**"
### 5.1 **Key Idea**

Can I SSH from the inside out and use that to reenter from the outside back in?
Allow someone on a remote server to access a service running on your Kali box.

```bash
# Syntax
# -R = Remote forwarding
# REMOTE_PORT = Port opened on the remote system
# TARGET_IP:PORT = The real destination you want the traffic to go to (as seen by the local machine — the one executing the SSH command)
# user@REMOTE_MACHINE = The system I'm SSH'ing into
ssh -R [REMOTE_PORT]:[TARGET_IP]:[TARGET_PORT] user@REMOTE_MACHINE

# Example from kali2
# "From Kali 2, SSH into Kali 3 and open port 9090 on Kali 3. Any traffic sent to Kali 3:9090 will be secretly tunneled back into Kali 2’s SSH port (22)."
ssh -R 9090:localhost:22 kali3@192.168.3.3


# From Kali 3, or any system that can reach it, run:
ssh kali2@localhost -p 9090
```
### 5.2 **localhost**

- localhost would mean the machine you are on and sending the traffic to your loopback.
- local host can be replaced with any IP my box can reach.

```css
[Your command on Kali 3]
ssh -R 9090:localhost:22 user@Kali1

Kali 1:
    Opens port 9090
    Sends anything that hits 9090 → over SSH → to 127.0.0.1:22 on Kali 3
```
### 5.3 **Troubleshooting** 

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
### 5.4 **Extra Flags**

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
# 8. SSH Checklist

## When in doubt:

- “I want to **open a port on [X]**, send that traffic through SSH into [Y], and have it land at [Z].”
### 1. **Where am I running the command from?**

> _“I am on [which machine]? (IP, role, hostname)”_  
> _This machine is considered **local** to SSH._

---
### 2. **Who am I SSHing into?**

> _“I’m connecting to [user@remote_IP]”_  
> _This is the **remote** system to SSH._

---
### 3. **Where do I want to expose the listening port?**

- If it's **on my box (local)** → use `-L`
- If it's **on the other box (remote)** → use `-R

---
### 4. **Where should the tunnel _forward to_?**

> _“Where is the actual destination service?” (IP:port)_  
> Must be reachable **from the system running the command.**

---
### 5. **What port will I connect to, and on which machine, to use the tunnel?**

> _This is how you test the tunnel (e.g., curl localhost:8080 on local)._  
> _Or ssh user@localhost -p 9090 on remote._

---
### 6. **Can each machine reach the other? Can the destination service be reached?**

> If not, don’t troubleshoot the tunnel — troubleshoot the **network reachability** first using `ping`, `tcpdump`, `curl`, `nc`, etc.

- - -

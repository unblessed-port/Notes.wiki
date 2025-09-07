- - -
# 1. top (Real-Time Resource Monitor - CLI)

### 1.1 What It Shows
- CPU usage per process
- Memory and swap usage
- Load average
- Running vs sleeping tasks
- Process ID, user, memory, CPU %

| Key | Function                   |
|-----|----------------------------|
| `q` | Quit                       |
| `k` | Kill a process (enter PID) |
| `r` | Renice a process           |
| `M` | Sort by memory usage       |
| `P` | Sort by CPU usage          |

*Notes:* `k` will prompt for a **PID** and then a **signal** (default `15`, SIGTERM). `r` will prompt for a **nice value** (lower value = higher priority).

- - -
# 2. htop (Improved Top - TUI)

```bash
sudo apt install htop
htop
```
### 2.1 What It Shows
- Graphical CPU/memory/swap meters
- Tree view of processes
- Easy navigation, search, and filtering
- Color-coded output
### 2.2 Advantages over `top`
- Use arrows to scroll
- Press `F9` to kill processes
- Press `F4` to filter by process name
- See command line args for each process

- - -
# 3. ps (Snapshot of Current Processes)

```bash
ps aux
```

| Flag | Meaning                                 |
|------|-----------------------------------------|
| `a`  | Show processes for **all users**        |
| `u`  | Show the **user** who owns the process  |
| `x`  | Include **non-terminal** (daemon) procs |

Filter by keyword:

```bash
ps aux | grep ssh
```

- **Use case**
  - Precise output to feed into scripts
  - Search or filter for specific processes

- **Red Team**
  - Use top/htop to see what's running
    - Is there an EDR/AV using a ton of CPU?
    - Can I blend in by mimicking a high-usage process?
    - Is there a sleeping root-owned process that I can hijack/inject into?
    - `ps` is a one-time snapshot (non-interactive). It **does show PIDs**, but unlike `top`/`htop` it won’t update in real time or offer kill/renice prompts.

- - -

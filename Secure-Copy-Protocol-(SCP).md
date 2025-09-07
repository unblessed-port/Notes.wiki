- - -
# 1. Overview

- `scp` is used to securely copy files or directories between machines over SSH. It works on **Linux, macOS**, and **Windows (via PowerShell + OpenSSH or apps like WinSCP)**. It uses the **SSH protocol**, so it's encrypted and requires login credentials (user/password or SSH key).

- - -
# 2. SCP from local host to remote host

```bash
# Syntax
scp [source_file] [user]@[remote_host]:[remote_path]

# Example
scp ~/testfile.txt kali@192.168.10.2:/home/kali/
```

- - -
# 3. SCP Remote to Local While on Local

```bash
# Syntax
scp [user]@[remote_host]:[remote_file] [local_path]

# Example
scp kali@192.168.10.2:/home/kali/testfile.txt ~/
```

- - -
# 4. SCP: Entire Directory

``` bash
# Syntax
scp -r [source_dir] [user]@[remote_host]:[remote_path]

# Example (-r recursive, be careful)
scp -r ~/testdir kali@192.168.10.2:/home/kali/
```

- - - 
# 5. SCP to a Non-Standard Port

By default, `scp` uses port 22. You can change it with `-P`.

```bash
# Syntax
scp -P [port] [source] [user]@[host]:[dest]

# Example
scp -P 2222 ~/testfile.txt kali@192.168.10.2:/home/kali/
```

- - -
# 6. SCP to an IPv6 Address

- IPv6 Addresses **MUST** wrapped with []
- Must specify interface with "%interface" for link-local ONLY
	- Only for **link-local IPv6 addresses** (starting with `fe80::/10`)

```bash
# Syntax
scp [file] [user]@[IPv6]:[path]

# Example
scp ~/testfile.txt kali@[fe80::5054:ff:fe12:3456%eth1]:/home/kali/
```

- - -
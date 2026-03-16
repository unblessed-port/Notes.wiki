kali1 192.168.100.20 
kali2(fw) 192.168.100.30 - 172.16.200.30 
kali3 172.16.200.40


### IPTABLES
# EXERCISE 1
1. Allow Kali1 to SSH and FTP into Firewall
iptables -A INPUT -p tcp --dport 22 -d 192.168.100.30 -j ACCEPT

2. Allow SSH and TELNET from Kali3 into the Firewall
iptables -A INPUT -p tcp --dport 22 -s 172.16.200.40 -j ACCEPT
iptables -A INPUT -p tcp --dport 23 -s 172.16.200.40 -j ACCEPT

3. Reject all users on the Firewall from doing any web-requests to Kali3
iptables -A OUTPUT -p tcp --dport 80 -d 172.16.200.40 -j REJECT

4. Modify all web-requests from Kali1 going to Kali3 to the source address of 172.16.200.30
iptables -t nat -A POSTROUTING -p tcp --dport 80 -s 192.168.100.20 -j SNAT --to-source 172.16.200.30
iptables -A FORWARD -p tcp --dport -d 172.16.200.40 -j ACCEPT
iptables -A FORWARD -p tcp --sport -s 172.16.200.40 -j ACCEPT

5. Allow all communications on the Loopback of the firewall
iptables -A INPUT -i lo -j ACCEPT

6. Drop all INPUT and FORWARD policies
iptables -P INPUT DROP
iptables -P FORWARD DROP


# EXERCISE 2
1. Allow Kali1 to SSH into the Firewall
iptables -A INPUT -p tcp --dport 22 -s 192.168.100.20 -j ACCEPT

2. Allow Kali1 to connect to Kali3 with tftp
iptables -A FORWARD -p udp --dport 69 -d 172.16.200.40 -j ACCEPT
iptables -A FORWARD -p udp --sport 69 -s 172.16.200.40 -j ACCEPT

3. Redirect all tcp traffic hitting the Firewall from Kali1 on port 8080 to Kali3 on port 80
iptables -t nat -A PREROUTING -p tcp --dport 8080 -s 192.168.100.20 -j DNAT --to-destination 172.16.200.40:80
iptables -A FORWARD -p tcp --dport 80 -d 172.16.200.40 -j ACCEPT
iptables -A FORWARD -p tcp --sport 80 -s 172.16.200.40 -j ACCEPT

4. Drop all users on the Firewall from using ftp on Kali1
iptables -A OUTPUT -p tcp --dport 21 -d 192.168.100.20 -j DROP

5. Allow all communications on the Loopback of the firewall
iptables -A INPUT -i lo -j ACCEPT

6. Drop all INPUT and FORWARD policies
iptables -P INPUT DROP
iptables -P FORWARD DROP



kali1 192.168.100.20 
kali2(fw) 192.168.100.30 - 172.16.200.30 
kali3 172.16.200.40


### TUNNELING
# EXERCISE 1
1. From Kali1:9182, create a local port forward to Kali3:22 through the Firewall
ssh kali2@192.168.100.30 -L 9182:172.16.200.40:22

2. From Kali1, create a remote port forward on the Firewall:8080 that will bring traffic back to Kali1:80
ssh kali2@192.168.100.30 -R 8080:192.168.100.20:80 

3. Stand up a python3 web-server on Kali1
python3 -m http.server 80

4. Using the local port forward in question 1, connect to kali3 via ssh and test the remote port forward by curling the firewall at 172.16.200.30:8080
ssh kali3@localhost -p 9182
curl http://172.16.200.30:8080

### BASH
1. Create a bash script that is menu driven. Have the script run until the users chooses to exit. 
ALSO, make sure the bash script can do the following:

2. If Pinging the Firewall is successful, just echo 'Firewall online'
3. curl www.wtfismyip.com/yaml
4. Run `netstat -pant` to list active connections
5. Run `ps aux | grep bash | wc -l` and just echo 'There are $ bash processes running' 
6. Give the user the option to exit

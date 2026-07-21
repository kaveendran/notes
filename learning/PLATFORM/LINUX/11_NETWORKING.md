# 11 — Networking

## Theory

### Network Stack Layers
```
Application Layer  (HTTP, SSH, DNS)
Transport Layer    (TCP, UDP) — ports, reliability
Network Layer      (IP) — routing, addressing
Data Link Layer    (Ethernet, WiFi) — MAC addresses
Physical Layer     (cables, signals)
```

### IP Addresses
- **IPv4**: 32-bit, dotted decimal: `192.168.1.100`
- **IPv6**: 128-bit, hex colon: `2001:db8::1`
- **CIDR**: `192.168.1.0/24` — /24 means 24-bit network mask = 256 addresses

### Subnetting Quick Reference
| CIDR | Hosts | Mask |
|------|-------|------|
| /32 | 1 | 255.255.255.255 |
| /30 | 2 | 255.255.255.252 |
| /29 | 6 | 255.255.255.248 |
| /28 | 14 | 255.255.255.240 |
| /24 | 254 | 255.255.255.0 |
| /16 | 65534 | 255.255.0.0 |
| /8 | 16M | 255.0.0.0 |

---

## Interface Configuration

### ip — Modern Network Configuration (replaces ifconfig)
```bash
# Interfaces
ip link show                          # list all interfaces
ip link show eth0                     # specific interface
ip link set eth0 up                   # bring up
ip link set eth0 down                 # bring down
ip link set eth0 mtu 9000             # set MTU (jumbo frames)

# IP addresses
ip addr show                          # all addresses
ip addr show eth0                     # specific interface
ip addr add 192.168.1.10/24 dev eth0  # add IP
ip addr del 192.168.1.10/24 dev eth0  # remove IP

# Routing
ip route show                         # routing table
ip route add default via 192.168.1.1  # default gateway
ip route add 10.0.0.0/8 via 192.168.1.254  # static route
ip route del default                  # remove default route
ip route get 8.8.8.8                 # which route would be used?

# Neighbours (ARP cache)
ip neigh show                        # ARP table
ip neigh flush all                   # clear ARP cache
```

### Legacy (still common on older systems)
```bash
ifconfig                             # show all interfaces
ifconfig eth0                        # specific
ifconfig eth0 up/down
ifconfig eth0 192.168.1.10 netmask 255.255.255.0
route -n                             # routing table (numeric)
```

### NetworkManager
```bash
nmcli device status                  # list devices
nmcli connection show                # list connections
nmcli connection up eth0            # bring up connection
nmcli connection down eth0          # bring down
nmcli device connect eth0           # connect device
nmcli general status                 # overall status
nmtui                                # text-based UI
```

### Static IP via config files
```bash
# Debian/Ubuntu: /etc/netplan/*.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      addresses:
        - 192.168.1.10/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]

sudo netplan apply                   # apply changes

# RHEL/CentOS: /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE=eth0
BOOTPROTO=static
IPADDR=192.168.1.10
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
ONBOOT=yes
```

---

## DNS

```bash
# Name resolution
cat /etc/resolv.conf               # DNS servers
cat /etc/hosts                     # local overrides
cat /etc/nsswitch.conf             # resolution order (files then dns)

nslookup google.com               # basic DNS query
nslookup google.com 8.8.8.8      # use specific DNS server

dig google.com                    # detailed DNS query
dig google.com A                  # query A record
dig google.com MX                 # mail exchange
dig google.com AAAA               # IPv6
dig -x 8.8.8.8                   # reverse lookup
dig @8.8.8.8 google.com          # use specific DNS
dig +short google.com             # minimal output

host google.com                   # simple lookup
host -t MX google.com             # MX records

# Test DNS resolution
systemd-resolve --status          # systemd-resolved info
resolvectl query google.com       # query via systemd-resolved
```

---

## Connection Testing

```bash
ping 8.8.8.8                     # ICMP echo (Ctrl+C to stop)
ping -c 5 8.8.8.8               # send 5 packets
ping -i 0.2 8.8.8.8             # faster interval
ping6 2001:4860:4860::8888      # IPv6 ping

traceroute google.com            # path to destination
traceroute -n google.com         # numeric (no DNS, faster)
mtr google.com                   # live ping+traceroute
tracepath google.com             # no root required

# Test TCP connection
telnet 192.168.1.1 80            # test TCP port
nc -zv 192.168.1.1 80           # netcat: test port
nc -zv 192.168.1.1 80-100       # range of ports
nc -l 8080                       # listen on port 8080

# curl for HTTP testing
curl -I https://example.com      # headers only
curl -v https://example.com      # verbose
curl -o /dev/null -w "%{http_code}\n" https://example.com   # status code
curl -L https://example.com      # follow redirects
curl -u user:pass https://api.example.com  # basic auth
curl -H "Authorization: Bearer $TOKEN" https://api.example.com
curl -X POST -d '{"key":"val"}' -H "Content-Type: application/json" https://api.example.com
curl --connect-timeout 5 --max-time 30 https://example.com

wget https://example.com/file.tar.gz      # download file
wget -q -O - https://example.com          # quiet, stdout
wget -c https://example.com/bigfile       # resume download
```

---

## Port and Socket Inspection

```bash
# ss — modern socket statistics (replaces netstat)
ss -tunlp                            # TCP+UDP, listening, numeric, with PID
ss -tnp                              # TCP established connections
ss -s                                # summary statistics
ss -tn dst 192.168.1.1              # connections to specific host
ss -tn sport :22                    # connections from source port 22
ss -tn dport :80                    # connections to destination port 80

# netstat (legacy but still widely used)
netstat -tunlp                       # same as ss above
netstat -rn                          # routing table
netstat -i                           # interface stats

# Check what's listening on a port
ss -tlnp | grep :80
lsof -i :80
fuser 80/tcp
```

---

## Firewall

### iptables (traditional)
```bash
iptables -L -n -v              # list all rules
iptables -L INPUT -n -v        # INPUT chain only
iptables -A INPUT -p tcp --dport 22 -j ACCEPT    # allow SSH
iptables -A INPUT -p tcp --dport 80 -j ACCEPT    # allow HTTP
iptables -A INPUT -j DROP                          # drop everything else
iptables -I INPUT 1 -p tcp --dport 443 -j ACCEPT  # insert at position 1
iptables -D INPUT 3                                # delete rule 3
iptables -F INPUT                                  # flush INPUT chain
iptables -P INPUT DROP                             # set default policy

# Save/restore
iptables-save > /etc/iptables/rules.v4
iptables-restore < /etc/iptables/rules.v4
```

### nftables (modern, replaces iptables)
```bash
nft list ruleset               # list all rules
nft list table ip filter       # specific table
nft add table ip filter
nft add chain ip filter input { type filter hook input priority 0\; policy drop\; }
nft add rule ip filter input tcp dport 22 accept
nft add rule ip filter input tcp dport { 80, 443 } accept
nft -f /etc/nftables.conf      # load from file
```

### ufw (Uncomplicated Firewall — Ubuntu)
```bash
sudo ufw status                 # show rules and status
sudo ufw status verbose         # verbose output
sudo ufw enable                 # enable
sudo ufw disable                # disable

sudo ufw allow 22               # allow SSH by port
sudo ufw allow ssh              # allow SSH by name
sudo ufw allow 80/tcp           # specific protocol
sudo ufw allow from 192.168.1.0/24 to any port 22   # from subnet only
sudo ufw deny 23               # deny telnet
sudo ufw delete allow 80       # remove rule
sudo ufw reset                  # reset all rules
sudo ufw logging on             # enable logging
```

### firewalld (RHEL/CentOS)
```bash
sudo firewall-cmd --state                              # running?
sudo firewall-cmd --get-zones                          # list zones
sudo firewall-cmd --get-active-zones                   # active zones
sudo firewall-cmd --zone=public --list-all             # zone details

sudo firewall-cmd --zone=public --add-service=http     # allow HTTP (temporary)
sudo firewall-cmd --zone=public --add-service=https    # allow HTTPS (temporary)
sudo firewall-cmd --zone=public --add-port=8080/tcp   # specific port
sudo firewall-cmd --runtime-to-permanent               # make permanent
# OR use --permanent flag from start:
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --reload

sudo firewall-cmd --zone=public --remove-service=http  --permanent
```

---

## Packet Capture

```bash
# tcpdump
sudo tcpdump -i eth0                          # capture all on eth0
sudo tcpdump -i eth0 port 80                  # HTTP traffic only
sudo tcpdump -i eth0 host 192.168.1.100       # specific host
sudo tcpdump -i eth0 -w capture.pcap          # write to file
sudo tcpdump -r capture.pcap                  # read from file
sudo tcpdump -i eth0 -c 100                   # capture 100 packets
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'  # SYN packets

# Wireshark (GUI, read pcap files)
wireshark capture.pcap
```

---

## SSH

```bash
# Basic connection
ssh user@host
ssh -p 2222 user@host             # non-standard port
ssh -i ~/.ssh/mykey user@host     # specific key
ssh -X user@host                  # X11 forwarding (GUI apps)
ssh -A user@host                  # agent forwarding

# Key management
ssh-keygen -t ed25519 -C "email"  # generate key (ed25519 preferred)
ssh-keygen -t rsa -b 4096         # RSA 4096-bit
ssh-copy-id user@host             # copy public key to server
cat ~/.ssh/id_ed25519.pub | ssh user@host "cat >> ~/.ssh/authorized_keys"

# SSH config file (~/.ssh/config)
Host myserver
    HostName 192.168.1.100
    User alice
    Port 2222
    IdentityFile ~/.ssh/mykey
    ForwardAgent yes

# Then just: ssh myserver

# Tunneling
ssh -L 8080:localhost:80 user@host      # local port forward
ssh -R 8080:localhost:80 user@host      # remote port forward
ssh -D 9090 user@host                   # SOCKS proxy

# Server config: /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers alice bob
Port 22
MaxAuthTries 3

sudo systemctl restart sshd
```

---

## Lab Exercises

**Exercise 1**: Network interface inspection.
```bash
ip addr show
ip route show
ip neigh show
```

**Exercise 2**: DNS deep dive.
```bash
dig google.com A
dig google.com MX
dig -x $(dig +short google.com | head -1)   # reverse lookup of google's IP
```

**Exercise 3**: Port scanning your own machine.
```bash
ss -tlnp
nmap localhost                               # full scan (install nmap)
nmap -sV localhost                           # service version detection
```

**Exercise 4**: Firewall management (ufw).
```bash
sudo ufw status
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
sudo ufw status verbose
```

**Exercise 5**: Test an HTTP endpoint.
```bash
curl -v http://localhost/ 2>&1 | head -40
curl -o /dev/null -s -w "Status: %{http_code}, Time: %{time_total}s\n" http://localhost/
```

---

## Gotchas / Traps
- `ip addr add` changes are **not persistent** — use netplan, NetworkManager, or ifcfg files.
- Flushing iptables without a default ACCEPT policy will lock you out of SSH.
- `ss` replaces `netstat` — `netstat` is deprecated but still works on most distros.
- `ufw enable` takes effect immediately — ensure SSH (port 22) is allowed first.
- `ssh-keygen` default algorithm is RSA; use `ed25519` for better security and smaller keys.
- `PasswordAuthentication no` in sshd_config requires that public keys are set up BEFORE you disable passwords — test in a second session.
- `ping` is sometimes blocked by firewall or policy — a failed `ping` doesn't mean a host is down.
- MTU mismatch causes mysterious packet loss — check with `ping -M do -s 1472 host` (PMTUD).

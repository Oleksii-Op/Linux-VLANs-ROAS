# VLAN and Router-on-a-Stick (ROAS) Configuration Lab on Linux

## Navigation
- [Purpose of the Lab](#purpose-of-the-lab)  
- [Topology Overview](#topology-overview)  
- [VLAN Information](#vlan-information)  
- [Devices Used](#devices-used)  
- [End-Host Configuration](#end-host-configuration)  
- [Lab Steps](#lab-steps)  
  - [1. Configuring end hosts](#configuring-end-hosts)  
  - [2. Configuring Switch 1 (Linux-Switch)](#configuring-switch-1-linux-switch)  
  - [3. Configuring Switch 2 (Linux-Switch-2)](#configuring-switch-2-linux-switch-2)  
  - [4. Configuring Inter-VLAN Routing using ROAS](#configuring-inter-vlan-routing-using-roas)  
  - [5. Test connectivity and 802.1Q tags](#test-connectivity-and-8021q-tags)  
- [Expected Results](#expected-result)

---

## Purpose of the Lab
This lab demonstrates how to:  
- Segment a network using **VLANs**.  
- Implement **Inter-VLAN routing** using the **Router-on-a-Stick (ROAS)** approach.  
- Verify VLAN tagging (802.1Q) and inter-VLAN connectivity.  

This simulation uses Linux-based containers to act as switches, routers, 
and end hosts, making it a portable and cost-effective learning environment.

---

## Topology Overview
![Lab Topology](vlan_1754210885510_0.png)  
- Two Linux-based virtual switches  
- One Linux-based router performing ROAS  
- Six Debian-based PCs distributed across three VLANs

---

## VLAN Information
- **VLAN 10:** `192.168.10.0/24`  
- **VLAN 20:** `192.168.20.0/24`  
- **VLAN 30:** `192.168.30.0/24`  

Each VLAN is isolated at Layer 2 but connected through the router using VLAN subinterfaces.

---

## Devices Used
- **Linux-Switch (Switch 1)**  
  Debian container acting as a VLAN-aware switch with 6 interfaces.  
- **Linux-Switch-2 (Switch 2)**  
  Debian container acting as a smaller VLAN-aware switch with 3 interfaces.  
- **Linux-Router**  
  Debian container implementing Router-on-a-Stick using VLAN subinterfaces.  
- **PC1 – PC6**  
  Debian-based end hosts configured with VLAN-specific IP addresses and gateways.

Dockerfile for all the devices
```dockerfile
FROM gns3/ipterm
RUN apt-get update && \
    apt-get install -y iptables iproute2 net-tools iputils-ping nmap hping3 conntrack && \
    apt-get clean
```
---




## End-Host Configuration
	- PC1
		- IP address: 192.168.10.1
		- Netmask: /24
		- Default gateway: 192.168.10.254
		- VLAN: 10
	- PC2
		- IP address: 192.168.10.2
		- Netmask: /24
		- Default gateway: 192.168.10.254
		- VLAN: 10
	- PC3
		- IP address: 192.168.20.1
		- Netmask: /24
		- Default gateway: 192.168.20.254
		- VLAN: 20
	- PC4
		- IP address: 192.168.20.2
		- Netmask: /24
		- Default gateway: 192.168.20.254
		- VLAN: 20
	- PC5
		- IP address: 192.168.30.1
		- Netmask: /24
		- Default gateway: 192.168.30.254
		- VLAN: 30
	- PC6
		- IP address: 192.168.10.3
		- Netmask: /24
		- Default gateway: 192.168.10.254
		- VLAN: 10

## Lab Steps
## Configuring end hosts
Set IP addresses and default routes on PCs as below
```bash
root@PC1:~# ip addr add 192.168.10.1/24 dev eth0
root@PC1:~# ip route add default via 192.168.10.254
root@PC1:~# ip -br a && ip r
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UNKNOWN        192.168.10.1/24 fe80::42:96ff:fe05:4200/64 
default via 192.168.10.254 dev eth0 
192.168.10.0/24 dev eth0 proto kernel scope link src 192.168.10.1 
```

## Configuring Switch 1 (Linux-Switch)
1. First, we have to create a Bridge interface.
```bash
root@Linux-Switch:~# ip link add br0 type bridge vlan_filtering 1
```
2. Connect all interfaces eth0-eth5 to the bridge
```bash
root@Linux-Switch:~# ip link set eth0 master br0
#repeat the same for eth1,eth2,eth3,eth4,eth5
```
3. Set each access interface in its VLAN
```bash
# Interface eth1 -> VLAN 10
root@Linux-Switch:~# bridge vlan add dev eth1 vid 10 pvid untagged

# Interface eth2 -> VLAN 10
root@Linux-Switch:~# bridge vlan add dev eth2 vid 10 pvid untagged

# Interface eth3 -> VLAN 20
root@Linux-Switch:~# bridge vlan add dev eth3 vid 20 pvid untagged

# Interface eth4 -> VLAN 20
root@Linux-Switch:~# bridge vlan add dev eth4 vid 20 pvid untagged

# Interface eth0 -> Trunk link
root@Linux-Switch:~# bridge vlan add dev eth0 vid 10
root@Linux-Switch:~# bridge vlan add dev eth0 vid 20

# Interface eth5 -> Trunk link
root@Linux-Switch:~# bridge vlan add dev eth5 vid 10
# On eth5 we allow only VLAN 10 for now
```

4. Set the interfaces up
```bash
root@Linux-Switch:~# ip link set up dev br0
root@Linux-Switch:~# ip link set up dev eth0
root@Linux-Switch:~# ip link set up dev eth1
root@Linux-Switch:~# ip link set up dev eth2
root@Linux-Switch:~# ip link set up dev eth3
root@Linux-Switch:~# ip link set up dev eth4
root@Linux-Switch:~# ip link set up dev eth5
```

5. Verify the configuration
```bash
root@Linux-Switch:~# ip a    
1: lo: cut
2: br0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 02:42:a1:9a:99:00 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:a1ff:fe9a:9900/64 scope link 
       valid_lft forever preferred_lft forever
14: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:a1:9a:99:00 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:a1ff:fe9a:9900/64 scope link 
       valid_lft forever preferred_lft forever
18: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:a1:9a:99:01 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:a1ff:fe9a:9901/64 scope link 
       valid_lft forever preferred_lft forever
20: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:a1:9a:99:02 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:a1ff:fe9a:9902/64 scope link 
       valid_lft forever preferred_lft forever
21: eth3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:a1:9a:99:03 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:a1ff:fe9a:9903/64 scope link 
       valid_lft forever preferred_lft forever
22: eth4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:a1:9a:99:04 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:a1ff:fe9a:9904/64 scope link 
       valid_lft forever preferred_lft forever
23: eth5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:a1:9a:99:05 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:a1ff:fe9a:9905/64 scope link 
       valid_lft forever preferred_lft forever
```
All interface are in the UP state

## Configuring Switch 2 (Linux-Switch-2)
1. Create a Bridge interface.
```bash
root@Linux-Switch-2:~# ip link add br0 type bridge vlan_filtering 1
```

2. Connect all interfaces eth0-eth2 to the bridge
```bash
root@Linux-Switch-2:~# ip link set eth0 master br0
#repeat the same for eth1,eth2
```

3. Set each access interface in its VLAN
```bash
# Interface eth1 -> VLAN 10
root@Linux-Switch-2:~# bridge vlan add dev eth1 vid 10 pvid untagged

# Interface eth2 -> VLAN 30
root@Linux-Switch-2:~# bridge vlan add dev eth2 vid 30 pvid untagged

# Interface eth0 -> Trunk link
root@Linux-Switch-2:~# bridge vlan add dev eth0 vid 10
root@Linux-Switch-2:~# bridge vlan add dev eth0 vid 30 
```

4. Set the interfaces up
```bash
root@Linux-Switch-2:~# ip link set up dev br0
root@Linux-Switch-2:~# ip link set up dev eth0
root@Linux-Switch-2:~# ip link set up dev eth1
root@Linux-Switch-2:~# ip link set up dev eth2
```

5. Verify the configuration
```bash
root@Linux-Switch-2:~# ip a
1: lo: cut
2: br0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 02:42:ee:b3:1f:00 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:eeff:feb3:1f00/64 scope link 
       valid_lft forever preferred_lft forever
24: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:ee:b3:1f:00 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:eeff:feb3:1f00/64 scope link 
       valid_lft forever preferred_lft forever
27: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:ee:b3:1f:01 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:eeff:feb3:1f01/64 scope link 
       valid_lft forever preferred_lft forever
28: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master br0 state UNKNOWN group default qlen 1000
    link/ether 02:42:ee:b3:1f:02 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42:eeff:feb3:1f02/64 scope link 
       valid_lft forever preferred_lft forever 
```

# Configuring Inter-VLAN Routing using ROAS
1. Add virtual vlan interfaces on eth0 for VLAN 10,20 and 30
```bash
root@Linux-Router:~# ip link add link eth0 name eth0.10 type vlan id 10
root@Linux-Router:~# ip link add link eth0 name eth0.20 type vlan id 20
root@Linux-Router:~# ip link add link eth0 name eth0.30 type vlan id 30 
```

2. Configure IP addresses on these interfaces in its VLAN
```bash
root@Linux-Router:~# ip addr add 192.168.10.254/24 dev eth0.10
root@Linux-Router:~# ip addr add 192.168.20.254/24 dev eth0.20
root@Linux-Router:~# ip addr add 192.168.30.254/24 dev eth0.30
```

3. Bring the interface up
```bash
root@Linux-Router:~# ip link set dev eth0.10 up
root@Linux-Router:~# ip link set dev eth0.20 up
root@Linux-Router:~# ip link set dev eth0.30 up 
```

4. Check whether IP Forwarding is enabled
```bash
root@Linux-Router:~# cat /proc/sys/net/ipv4/ip_forward
1 
```
Or enable it ,if it is 0
```bash
sysctl -w net.ipv4.ip_forward=1
```

Now that all devices are configured, the next step - is to verify connectivity


## Test connectivity and 802.1Q tags
Pinging PC2 from PC1
```bash
root@PC1:~# ping 192.168.10.2 -c 1
PING 192.168.10.2 (192.168.10.2) 56(84) bytes of data.
64 bytes from 192.168.10.2: icmp_seq=1 ttl=64 time=0.184 ms

--- 192.168.10.2 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.184/0.184/0.184/0.000 ms
```
Success

Now we will ping PC3 in VLAN 20 from PC1 in VLAN 10
```bash
root@PC1:~# ping 192.168.20.1 -c 1
PING 192.168.20.1 (192.168.20.1) 56(84) bytes of data.
64 bytes from 192.168.20.1: icmp_seq=1 ttl=63 time=0.357 ms

--- 192.168.20.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.357/0.357/0.357/0.000 ms
```
There is connectivity, but we have to verify that 802.1Q tags are used
![vlan10_1754214114181_0.png](vlan10_1754214114181_0.png)

We can see a packet with 802.1Q tag that belongs to VLAN 10 going from Switch1 to Router
![vlan20_1754214128850_0.png](vlan20_1754214128850_0.png)

And a packet with 802.1Q tag that belongs to VLAN 20 going from Router to Switch1
So, the Inter-VLAN routing works.


Next we ping PC5 in VLAN 30 from PC1 in VLAN 10
```bash
root@PC1:~# ping 192.168.30.1 -c 1
PING 192.168.30.1 (192.168.30.1) 56(84) bytes of data.
^C
--- 192.168.30.1 ping statistics ---
1 packets transmitted, 0 received, 100% packet loss, time 0ms
```

However, there is no reply.
We need allow traffic for VLAN 30 on Switch1 eth0 and eth5 interfaces

```bash
root@Linux-Switch:~# bridge vlan add dev eth0 vid 30
root@Linux-Switch:~# bridge vlan add dev eth5 vid 30
```

Now the problem is gone and PC1 can reach PC5
```bash
root@PC1:~# ping 192.168.30.1 -c 1
PING 192.168.30.1 (192.168.30.1) 56(84) bytes of data.
64 bytes from 192.168.30.1: icmp_seq=1 ttl=63 time=0.790 ms

--- 192.168.30.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.790/0.790/0.790/0.000 ms
```

![vlan30-req_1754214683334_0.png](vlan30-req_1754214683334_0.png)
And we see appropriate tagging in Wireshark
![vlan-30-resp_1754214703703_0.png](vlan-30-resp_1754214703703_0.png)


## Expected Result
- Devices in the same VLAN communicate directly.
- Devices in different VLANs communicate via the router.
- VLAN tagging is visible in packet captures.
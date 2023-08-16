- ARP scan (privileged user : root user)
 in same subnet
 (no. of hosts in a subnet)
 ARP request-> <- ARP reply

discover online hosts, without post scanning
 nmap -sn TARGETS

only to perform an ARP scan without port-scanning
 nmap -PR -sn TARGETS

send ARP queries to all valid IP addresses on your local networks
 arp-scan --localnet or simply arp-scan -l

if your system has more than one interface and you are interested in discovering the live hosts on one of them (eth0), specify using -I
 sudo arp-scan -I eth0 -l


-ICMP scan (remember that many firewalls block ICMP)
 (privileged user scan target outside local network)
 echo request
 timestamp request
 ICMP echo request-> <-ICMP echo response

use ICMP echo request to discover live hosts (send ICMP echo packets to every IP address on the subnet)
 nmap -PE TARGET
 namp -PE -sn TARGET    //without port scan

ICMP Timestamp requests
 nmap -PP TARGET
 nmap -PP -sn TARGET    //without port scan

ICMP Address Mask request
 nmap -PM TARGET
 nmap -PM -sn TARGET    //without port scan

-TCP/IP ping scan
 (privileged user scan target outside the local network)
 TCP ACK to poet 80    (-PA)                               //ACK-> <-RST (port open/closed)
 TCP SYN to port 443   (-PS)

 (unprivileged user scans target outside the local network)
 TCK 3-way handshake

* Privileged users (root and sudoers) can send TCP SYN packets and don’t need to complete the TCP 3-way handshake even if the port is open, as shown in the figure below. Unprivileged users have no choice but to complete the 3-way handshake if the port is open.

 SYN->
 SYN/ACK->
 <-RST

UDP ping scan (-PU)
UDP packet-> no response (port may be open)
<-ICMP (port closed)
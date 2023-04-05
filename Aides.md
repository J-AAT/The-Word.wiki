Subnets and IP Addressing:

All departments are on the same subnet with the IP address range of 192.168.100.0/24.
The Windows server acts as the DNS and DHCP server and has a static IP address of 192.168.100.1.
DHCP range for the users is set from 192.168.100.2 to 192.168.100.254, with a lease time of 24 hours.
Firewall Rules:

All incoming traffic from the departments is blocked by default, except for traffic required for network operation and management.
Outgoing traffic to specific websites and services is blocked, including social media websites such as Facebook and Reddit.
VPN traffic to the Globex network is allowed.
Remote access to the network is allowed through a secure connection with multifactor authentication.
Roles and IP addresses:

Router: 192.168.100.1
VPN: 192.168.1.1
Windows Server: 192.168.100.1
Network Infrastructure and Configuration Details:
| Device            | IP Address        | Subnet Mask     | Role             |
|-------------------|------------------|------------------|------------------|
| Router            | 192.168.100.1    | 255.255.255.0  | Gateway, Firewall  |
| VPN               | 192.168.1.1      | 255.255.255.0  | VPN Tunnel         |
| Windows Server    | 192.168.100.1    | 255.255.255.0  | DNS, DHCP server   |
| Switch            | 192.168.100.2-253| 255.255.255.0  | Network switch     |
| Sales Department  | 192.168.100.2-10 | 255.255.255.0  | End user           |
| Engineering Department    | 192.168.100.11-19| 255.255.255.0  | End user   |
| Operations Department     | 192.168.100.21-29| 255.255.255.0  | End user   |
| Marketing Department      | 192.168.100.31-39| 255.255.255.0  | End user   |

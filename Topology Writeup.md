Subnets and IP Addressing:
The subnet mask of 255.255.255.0 was chosen to handle the 40+ users that need IP addresses while allowing room for scalability with the 254 total IP address that a /24 CIDR can handle.
All departments are on the same subnet with the network address of 192.168.100.0/24.
The Default Gateway/Router is statically assigned the IP address of 192.168.100.1.
The Windows server acts as the DNS and DHCP server and has a static IP address of 192.168.100.100.
The EnergyWise File server will perform the role of storing the networks file resources and has a a static IP of 192.168.100.51.
DHCP range for the users is set from 192.168.100.101 to 192.168.100.254, with a lease time of 24 hours.
Firewall Rules:

All incoming traffic from the departments is blocked by default, except for traffic required for network operation and management.
Outgoing traffic to specific websites and services is blocked, including social media websites such as Facebook and Reddit, etc.
VPN traffic to the Globex network is allowed.
Remote access to the network is allowed through a secure connection with multifactor authentication.


Network Infrastructure and Configuration Details:
| Device            | IP Address        | Subnet Mask     | Role             |
|-------------------|------------------|------------------|------------------|
| Router            | 192.168.100.1/24    | 255.255.255.0  | Gateway, Firewall, VPN  |
| GlobeX Router            | 10.0.2.1/8 (Public IP)   | 255.0.0.0  | End of VPN Tunnel  |
| File Server           | 192.168.100.51/24  | 255.255.255.0  | File sharing server  |
| Windows Server    | 192.168.100.100/24    | 255.255.255.0  | DNS, DHCP server   |
| Sales Department  | 192.168.100.2-10/24 | 255.255.255.0  | End user           |
| Engineering Department    | 192.168.100.11-19/24| 255.255.255.0  | End user   |
| Operations Department     | 192.168.100.21-29/24| 255.255.255.0  | End user   |
| Marketing Department      | 192.168.100.31-39/24| 255.255.255.0  | End user   |


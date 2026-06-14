# Network Infrastructure (Infrastructure Team 1)

## Diagram
<img width="645" height="446" alt="image" src="https://github.com/user-attachments/assets/7a911dfc-14b0-4e6e-adc3-03a20485b426" />

The `infra1` router (rightmost router) was configured with a password and connected to an internet exit, and to a switch on port 13 which has a connection to the router (firewall) that grants access to the OpenStack Private Cloud.

Both switches have ports 13 and 14 assigned to VLAN 10. The middle table switch is connected to a node that has ip `172.16.10.253` and was used for running the models and its api.

The router has both PAT Overload into the TEC network and a static PAT setup for access through the 10.49.10.12:6543 to the service.

Static routes were setup to both the cloud network and the controller network.

## Router Configuration (Rightmost Router)

We had access to the rightmost router and could configure it as needed. The added configurations were as follows:
```cisco
Router>enable
Router#conf t
Router(config)#hostname INFRA1
Router(config)#enable secret your_secure_password

INFRA1(config)#interface g0/0/0
INFRA1(config-if)#ip address dhcp
INFRA1(config-if)#no shutdown

INFRA1(config)#interface g0/0/1
INFRA1(config-if)#ip address 172.16.10.254 255.255.255.0
INFRA(config-if)#no shutdown

INFRA1(config)#ip route 192.168.200.0 255.255.255.0 172.16.10.10
INFRA1(config)#ip route 192.168.133.0 255.255.255.0 172.16.10.10

INFRA1(config)#access-list 1 permit 172.16.10.0 0.0.0.255
INFRA1(config)#ip nat inside source list 1 interface g0/0/0 overload

INFRA1(config)#interface g0/0/0
INFRA1(config-if)#ip nat outside
INFRA1(config)#interface g0/0/1
INFRA1(config-if)#ip nat inside

INFRA1(config)#ip nat inside source static tcp 172.16.10.144 443 interface g0/0/0 6543
```


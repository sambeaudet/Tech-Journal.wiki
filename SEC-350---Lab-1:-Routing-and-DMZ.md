[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

[Lab Guide](https://docs.google.com/document/d/1U-vuOWs3Wg3Q9AuXX03ci-NFCjYoUHSMLQPJ_B0TWDk/edit?usp=sharing)

***

Step 1 - Establish interfaces on FW01
* set interfaces ethernet (eth#) description (name of network(SEC350-WAN)
* * set interfaces ethernet eth0 description SEC350-WAN

if need be, delete eth0 interface containing DHCP:
* delete interfaces ethernet eth0 address DHCP

For FW01, interfaces should be:
* eth0 - WAN
* eth1 - DMZ
* eth2 - LAN

set interfaces ethernet (eth#) address (network address/cidr)
* set interfaces ethernet eth0 address 10.0.17.28/24
* * should be set to the FW01 WAN interface IP (.28), NOT THE WAN GATEWAY  (.2) (which is on the WAN router, NOT FW01)

***

Step 2 - Gateway and DNS on FW01
* set system gateway-address (10.0.17.2)
* set system name-server (10.0.17.2)
* * 10.0.17.2 == WAN ("internet") gateway. Is also dns/name server

***

Step 3 - NAT and DNS Forwarding on FW01
* set nat source rule 10 description “NAT FROM DMZ to WAN”
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 172.16.50.0/29
* set nat source rule 10 translation address masquerade

**

* Do the same--rule 15 for "NAT FROM LAN to WAN"
* * outbound is the same, it is going out through WAN

**

* Configure DNS forwarding
* * set service dns forwarding listen-on eth1
* * * do the same for all interfaces

[Jump to "Firewall Rules"](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-4:-Network-Firewalls-I)
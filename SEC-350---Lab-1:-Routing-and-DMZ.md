[Lab Guide](https://docs.google.com/document/d/1U-vuOWs3Wg3Q9AuXX03ci-NFCjYoUHSMLQPJ_B0TWDk/edit?usp=sharing)

***

Step 1 - Establish interfaces on FW01
* set interfaces ethernet (eth#) description (name of network(SEC350-WAN)
* if need be, delete eth0 interface containing DHCP:
* * delete interfaces ethernet eth0 address DHCP

For FW01, interfaces should be:
* eth0 - WAN
* eth1 - DMZ
* eth2 - LAN

***

Step 2 - Gateway and DNS on FW01
* set system gateway-address
* set system name-server
In this lab, the generic server from the previous lab is configured to provide ip addresses to network clients. 

***Creating DHCP Pools***

On the dhcp server, under services-DHCP, you can assign ranges of IPs to be available for lease for each vlan segment. 
The range must not exceed the scope of their vlan, and ensure there are enough hosts available in these ranges.

* default gateway is the router address for that VLAN
* make sure netmask is correct

***Configure DHCP Relay***

DHCP requests are broadcasts and cannot cross a router without being directed.
The router must be told to forward requests from the vlans to the dhcp server with ip helper-address

* In this lab, on the East-Core-Switch, enter interface config for vlan 100
* * config t; interface vlan 100
* "ip helder-address (ip address of dhcp server)"

IP helper must be issued under each vlan interface to fulfill each one's requests

[Lab prep and results](https://docs.google.com/document/d/1eoxbPelXEh2i_djlZM7YYd-DY_8SK2YwodKKE_guOo4/edit?usp=sharing)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)
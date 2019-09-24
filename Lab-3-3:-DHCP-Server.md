In this lab, the generic server from the previous lab is configured to provide ip addresses to network clients. 
* Server pools will be configured which define the ranges of hosts that will receive addresses.
* When creating a pool for each vlan,
* * make sure the default gateway is the router address for that VLAN
* * adjust max users so that your client requirement is met.

DHCP Relay:
* DHCP requests are broadcasts and cannot cross a router without help.
* * You need to tell the router to forward them to the DHCP server with **ip helper-address (IP of DHCP server)**
* * On On East-Core-Switch, go into the interface configuration for FacStaff VLAN 100 (config t, interface vlan 100)
* * * Use "ip helper-address" to provide the IP address of the DHCP server. Repeat steps for each user vlan

* * Make sure to change devices from static to DHCP.

[Lab prep and results](https://docs.google.com/document/d/1eoxbPelXEh2i_djlZM7YYd-DY_8SK2YwodKKE_guOo4/edit?usp=sharing)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)
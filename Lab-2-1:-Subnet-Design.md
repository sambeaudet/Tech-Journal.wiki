[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)

In this lab:
* Configuring a university network with 5 subnets (+2 unused subnets/vlans)
* straightforward network setup

[Lab setup](https://docs.google.com/document/d/1Jw8-VlvFF1RWJv_4RAHyeDqFsT5EQ41ga7GZqgMEpjg/edit?usp=sharing)

Useful Commands:
* (config)ip routing 
* * turns on routing on multilayer switches

* (config)interface vlan 100 
* * brings you into vlan interface config mode

* (config-if)ip address 10.25.100.1 255.255.255.0 
* * set the ip address of 10.25.100.1 for vlan 100 on a routing switch

* (config-if-range)switchport access vlan (vlan name/#)
* * defines vlan for all ports in a range

[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)
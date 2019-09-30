PAT allows multiple clients on a single network to share a single IP address.

In this lab, the PC's on the 192.168.0.0/24 network are given 30.0.0.120 as their shared public IP.

[Guide](https://docs.google.com/document/d/17pSuPV1odO3HVHsRHVuSj3mA928MhWZIW_DR940heC8/edit?usp=sharing)

***Configuring PAT on Router 1***

define Inside and Outside interfaces

Create Address Pool
* ip nat pool (pool name) 30.0.0.120 30.0.0.120 netmask 255.0.0.0

Create access-list of hosts that can access address pool
* access-list 1 permit 192.168.0.0 0.0.0.255

Assign pool access rule to interface with nat statement
*  - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". 
* Overload states that the IP can be used by many (up to 64,000) clients
* * ip nat inside source list 1 pool (pool name) overload

check translations
* show ip nat translations

[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)
[Next: Network Firewalls I](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-4:-Network-Firewalls-I)

[Back: Logging](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-2:-Logging)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)



***

[Lab Guide](https://docs.google.com/document/d/1mlN0ZrWQ0MuXNNEyw-aGdV6oZSNZ2h1BLmzoF7-HMUc/edit?usp=sharing)

Goals:
* Segment network by adding new network and firewall (MGMT)
* Move Log01 to MGMT

                                                   ***

fw01 - LAN Configuration
* Create a new NAT source rule 15 for the lan
* * (SKIP -- this should already be done in Lab 1)

                           **

fw-mgmt
* Adapter 1: LAN
* Adapter 2: MGMT
* * set interface [addresses](https://docs.google.com/spreadsheets/d/1iLD_kMeBHZA18DOjgUJ113uFZU9njgEKCHHgJALDd1A/edit#gid=0)

* set gateway and nameserver to fw01's LAN interface address
* * 172.16.150.2

                           **

fw-mgmt NAT and DNS Configuration
* create NAT source rules and DNS forwarding on MGMT
* set hostname
* set system gateway and name server
* * 172.16.150.2

                           **

Fw01 Static Route

Tell packets going to MGMT to go through the LAN interface on fw-mgmt:
* set protocols static route 172.16.200.0/28 next-hop 172.16.150.3

                           **

Logging
* configure web01 and fw01 to send their logs to the new ip of log01

                           **

mgmt01 - Server 2019
* configure on SEC350-MGMT network
* mgmt01-yourname
* 172.16.200.11 /28
* Gateway & DNS 172.16.200.2

***

[Next: Network Firewalls I](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-4:-Network-Firewalls-I)

[Back: Logging](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-2:-Logging)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

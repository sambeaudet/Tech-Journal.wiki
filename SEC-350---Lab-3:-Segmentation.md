[Next: Network Firewalls I](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-4:-Network-Firewalls-I)

[Back: Logging](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-2:-Logging)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)



***

[Lab Guide](https://docs.google.com/document/d/1mlN0ZrWQ0MuXNNEyw-aGdV6oZSNZ2h1BLmzoF7-HMUc/edit?usp=sharing)

Goals:
* Segment network by adding new network and firewall (MGMT)
* Move Log01 to MGMT

fw01 - LAN Configuration
* Create a new NAT source rule 15 for the lan
* * (SKIP -- this should already be done in Lab 1)

fw-mgmt
* Adapter 1: LAN
* Adapter 2: MGMT
* * set interface [addresses]

(https://docs.google.com/spreadsheets/d/1iLD_kMeBHZA18DOjgUJ113uFZU9njgEKCHHgJALDd1A/edit#gid=0)
Fw01 Static Route

Tell packets going to MGMT to go through the LAN interface on fw-mgmt:
* set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
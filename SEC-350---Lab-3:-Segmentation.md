[Next: Network Firewalls I](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-4:-Network-Firewalls-I)

[Back: Logging](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-2:-Logging)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)



***

[Lab Guide](https://docs.google.com/document/d/1mlN0ZrWQ0MuXNNEyw-aGdV6oZSNZ2h1BLmzoF7-HMUc/edit?usp=sharing)

Fw01 Static Route

Tell packets going to MGMT to go through the LAN interface on fw-mgmt:
* set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
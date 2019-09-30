NAT works by translating a local/private address into a public/global address

The goal is to masquerade the webserver source ip, 10.0.0.2, with a public/global ip of 50.0.0.1, so pcs on the 30.0.0.0 network won't know the source ip of the webserver

[Guide](https://docs.google.com/document/d/1tErQpDkvXO02DP08FEjj8Jt0lBmRsG2aWyg0VUhsfwQ/edit?usp=sharing)

***Configuring Routing***

Router 1:
* ip route 30.0.0.0 255.0.0.0 20.0.0.1

Router 0:
* ip route 50.0.0.0 255.0.0.0 20.0.0.2

***Configuring Static NAT***

Router 1: (defining Inside and Outside interfaces)
* interface fastEthernet 0/0
* ip nat inside
* exit
* interface serial 0/0/0
* ip nat outside
* exit

***Static NAT Rule***

Router 1:
* ip nat inside source static 10.0.0.2 50.0.0.1


[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)
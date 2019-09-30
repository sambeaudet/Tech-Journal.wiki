![](https://drive.google.com/file/d/1SGVA9ailt0fEi_PxnYfptUtw0a22_O-D/view?usp=sharing)

NAT works by translating a local/private address into a public/global address

The goal is to masquerade the webserver source ip, 10.0.0.2, with a public/global ip of 50.0.0.1, so pcs on the 30.0.0.0 network won't know the source ip of the webserver

***Configuring Routing***

Router 1:
* ip route 30.0.0.0 255.0.0.0 20.0.0.1

Router 0:
* ip route 50.0.0.0 255.0.0.0 20.0.0.2

***Configuring Static NAT***

Router 1:
* interface fastEthernet 0/0
* ip nat inside
* exit
* interface serial 0/0/0
* ip nat outside
* exit

***Static NAT Rule***

Router 1:
* ip nat inside source static 10.0.0.2 50.0.0.1
[Next: Enterprise PKI Lab](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-9-%7C-Enterprise-PKI-Lab)

[Back: Firewall II and Web Proxies](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-5:-Firewall-2-and-Web-Proxies)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

***
[Lab Guide](https://docs.google.com/document/d/1ATCsZca8L8jHC_WiLY0I-lOqknBwXk_k2Re0Ni4Revw/edit)

**Goals**
* Configure DNS Server to serve "sec350.local" domain

                           **

**mgmt01**
* 172.16.200.11, SEC350-MGMT

Add DNS Role to mgmt01

                           **

**Configuring the sec350.local Forward Zones**
* in DNS manager, right click mgmt01-sam and do "Configure a DNS Server"
* Create a forward lookup zone
* This server maintains the zone
* sec350.local on Zone Name
* sec350.local.dns on Zone File
* Do not allow dynamic updates
* Yes, it should forward
* * IP of fw01 LAN interface

                           **

**Configuring sec350.local Reverse Zones**
* Right-click "Reverse Lookup Zones"
* New Zone
* Zone Type - Primary
* IPv4 RLZ
* 172.16.200 on RLZ Name
* rest defaults; Finish.

* Create A records with associated reverse pointers for all hosts

                           **

**Configuring the Hosts to use Our Local DNS Server**
* Make mgmt01-sam point to itself as DNS server
* You will need firewall rules to allow all hosts to properly nslookup eachother

                           **
* Configure firewalls to start forwarding DNS traffic to DNS server INSTEAD OF 10.0.2.17
* * set service dns forwarding listen-on eth1, eth2
* * set service dns forwarding domain sec350.local server 172.16.200.11

                           **
* IPs can now be changed to hostnames in rsyslog configs

***

[Next: Enterprise PKI Lab](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-9-%7C-Enterprise-PKI-Lab)

[Back: Firewall II and Web Proxies](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-5:-Firewall-2-and-Web-Proxies)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)
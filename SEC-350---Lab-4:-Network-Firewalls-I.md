[Next: Firewall II and Web Proxies](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-5:-Firewall-2-and-Web-Proxies)

[Back: Segmentation](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-3:-Segmentation)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)


***

[Lab Guide](https://docs.google.com/document/d/1GEpHMmcbMB65v13NQWQXoXcNGJHmi6HpeHxqoicNDtE/edit?usp=sharing)

Step 1 - Zone Policy Setting
* set zone-policy zone (WAN/DMZ/LAN) interface (eth0-3)

* set firewall name WAN-to-DMZ default-action drop
* set firewall name WAN-to-DMZ enable-default-log
* * **do the same for DMZ-to-WAN**

* set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
* set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
* * do same for LAN-to-DMZ
***
You can monitor **firewall logs** with
* tail /var/log/messages

***

Step 2 - Firewall rules
* allow http traffic **from** WAN to DMZ:
* * set firewall name WAN-to-DMZ rule 10 action accept
* * set firewall name WAn-to-DMZ rule 10 destination address (web01's address)
* * destination port 80
* * protocol tcp
* * description "Allow Wan Access to Web01 HTTP"

Tell DMZ-to-WAN to allow authorized connections initiated from the WAN back out again:
* set firewall name DMZ-to-WAN rule 1 action accept
* set firewall name DMZ-to-WAN rule 1 state established enable

**

DMZ and LAN Traffic
* set firewall name DMZ-to-LAN default-action drop
* set firewall name DMZ-to-LAN enable-default-log
* do same for LAN-to-DMZ
zone policy
* set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
* set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ

DMZ-to-LAN rule 10: Allow logging 
* set firewall name DMZ-to-LAN rule 10 
* action accept; destination address 172.16.200.11
* ; destination port 514; protocol udp

LAN-to-DMZ allowing 80/tcp from LAN to web01
* set firewall name LAN-to-DMZ rule 
* * on DMZ-to-LAN, make the rule to accept connections back out:
* * * action accept; state established enable

**

* On LAN-to-WAN:
* * action accept

**

* WAN-to-LAN:
* * create firewall, link zones, action accept; allow established connections

***

Step 3 - Configuring Fw-mgmt
* Create both zones; assign interfaces

* LAN-to-MGMT:
* * allow 514/udp from LAN to log01
* * Allow icmp to log01 from LAN
* * * action accept; dest. IP; protocol icmp

* MGMT-to-LAN:
* * Allow MGMT to initiate any connection
[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

***

[Next: Firewall II and Web Proxies](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-5:-Firewall-2-and-Web-Proxies)

[Back: Segmentation](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-3:-Segmentation)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)
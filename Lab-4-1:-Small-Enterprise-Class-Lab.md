In this lab, we created a small enterprise network with 5 vlans and a little over 1000 usable ips.
* Consists of:
* * Hospital Router, North and South-Core switches, Data-Center switch, North and South Wing switches, Counseling switch, DHCP server and DNS server, Web and Mail servers.

Configuring DNS:
* Assign appropriate IP address to the DNS server
* Connect to Data-Center-Core
* Enable DNS services
* Create A Records for your two servers:
* * ns.station-number-word.com (e.g. ns.twelve.com)
* * dhcp.station-number-word.com (e.g. dhcp.twelve.com)
* Update DHCP server to assign DNS server to clients
* Verify that clients can resolve server IP's

[Lab prep and results](https://docs.google.com/document/d/1zrVm0huzBmm2pG0M5sXCPxOYXptQ5pDvuHiaCDdxOGI/edit?usp=sharing)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)

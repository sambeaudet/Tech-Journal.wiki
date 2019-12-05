[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)

***

[Lab Guide](https://docs.google.com/document/d/1FREkWA7F0JQqWcrTCWP2hN9GfJ9Klt6lFTzpsHZg0TE/edit)

**Goals**
* Successfully ping between an IPv6 host at Champlain and an IPv6 Host at Middlebury

**Guidelines**
* 2620:E4:C000:0/64 assigned prefix to Champlain College

* 2001:1890:139D:0/64 assigned prefix to Middlebury College

* 1800:2200:185:0/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.

***

**Step 1: Configure the Champlain College Router**

1.

* Assign a General Prefix for the internal Champlain network
* * config mode: "ipv6 general-prefix champ-pre [ipv6_prefix_for_champlain]
* * * champ-pre refers to champlain's prefix; champ-pre can be anything
* * * "ipv6_prefix_for_champlain" is 2620:E4:C000:0/64

2.

* Configure FastEthernet 0/1 with an IP address using the named general prefix
* * "ipv6 address champ-pre ::0:0:0:1/64
* * * giving the interface the ip v6 address 2620:e4:c000:0:0:0:0:1 or 2620:e4:c000::1

3. 

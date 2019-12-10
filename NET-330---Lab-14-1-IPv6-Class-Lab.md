[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)

***

[Lab Guide](https://docs.google.com/document/d/1FREkWA7F0JQqWcrTCWP2hN9GfJ9Klt6lFTzpsHZg0TE/edit)

**Goals**
* Successfully ping between an IPv6 host at Champlain and an IPv6 Host at Middlebury

**Guidelines**
* **2620:E4:C000:0/64** assigned prefix to **Champlain College**

* **2001:1890:139D:0/64** assigned prefix to **Middlebury College**

* **1800:2200:185:0/64** is the network used by the **ISP, VTEL,** to connect **Champlain and Middlebury.**

***

**Step 1: Configure the Champlain College Router**

1.

* Assign a General Prefix for the internal Champlain network
* * config mode: "ipv6 general-prefix champ-pre [ipv6_prefix_for_champlain]
* * * champ-pre refers to champlain's prefix; champ-pre can be anything
* * * "ipv6_prefix_for_champlain" is 2620:E4:C000::0/64

2.

* Configure FastEthernet 0/1 with an IP address using the named general prefix
* * "ipv6 address champ-pre ::0:0:0:1/64
* * * giving the interface the ip v6 address 2620:e4:c000:0:0:0:0:1 or 2620:e4:c000::1

3. 

* Enable IPv6 local routing
* * global config: "ipv6 unicast-routing"

4.

* Make sure FastEth0/1 is not shutdown

***

**Step II: configure Champlain Host using SLAAC**

1.

SlAAC auto-assigns IP addresses based on the local routers prefix and host's MAC address

2. 

On Champlain Host
* Desktop IP:
* * Ipv6 - Auto-Config

3.

IP address should be something like 2620:e4:c000

4.

Desktop Command Prompt:
* ping 2620:e4:c000::1

***

**Step III: Repeat Steps I and II for Middlebury**

1.

Make sure to update the IPv6 networks/prefixes for Middlebury

***

**Step IV: Configure VTEL Router**

1.

Global Config: "ipv6 unicast-routing"

2.

Assign IP to F0/0 using 'eui'
* int fa0/0:
* * ipv6 address x.x.x.x::/64 eui-64 

3.

Make sure interface is not shut down

4.

Exit config and run
* "show ipv6 interface brief"
* * shows that IPv6 address is assigned

***

**Step V: Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses**

1.

On both routers Fa0/0,
* "ipv6 address autoconfig"

2.

Make sure interfaces are not shutdown

3.

make sure they have addresses on VTEL net
* "show ipv6 interface brief"

4.

Ping among VTEl addresses

***

**Step VI: Configure IPv6 RIP so that the Routers are Broadcast**

1.

On all 3 routers,
* on each interface using Ipv6,
* * enable RIP with a process number
* * * interface config mode:
* * * * "ipv6 rip processx enable"
* * * * * x can be any number, but 1 is fine

2. Exit config mode

view all networks on each router:
* "show ipv6 route"

**Ping champlain Host to Middlebury Host**

***

[back](https://github.com/sambeaudet/Tech-Journal/wiki/NET330-F19)
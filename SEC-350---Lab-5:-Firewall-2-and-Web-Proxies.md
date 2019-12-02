[Next: Enterprise DNS](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-6-%7C-Enterprise-DNS)

[Back: Network Firewalls I](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-4:-Network-Firewalls-I)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

***

[Lab Guide](https://docs.google.com/document/d/16WkKCVOkThEYW3fSr9uYqO1J1K8PdPdZsyKQ_12AeMQ/edit)

**Goals:**
* Add restrictions to web traffic
* Standardize timestamps
* enhance logging of failed firewall traffic for better analysis

                           **

**Logging of Firewall Denied Traffic**
* add kernel logging:
* * set system syslog host facility kern level debug

* check logs in splunk:
* * index="remote-syslog" process=kernel host="fw1-sam"

                           **

**Allowing Network Time Protocol (NTP)**
* Create rule on fw01 to allow web01 to update network time (udp/123) via the WAN.
* allow established traffic from WAN to DMZ

                           **

**Proxy01**
* Configure on DMZ; 172.16.50.4/29
* temporarily allow to initiate http traffic through WAN:
* * DMZ-to-WAN rule 15, destination port 80/tcp, SOURCE address 172.16.50.4

(Commit, but don't save. Type "exit discard" after installing proxy)

                           **

**Install Squid**
* yum install squid
* set proxy01 hostname
* add sudo user
* prevent remote root login in SELinux
* enable and start squid service
* add permanently to local firewall
* * services ssh, squid

                           **

* create backup of squid.conf in /etc/squid

                           **

Notice the Logging, ACL and Rules labeled <SEC350 XXX.  We define:
* A copy of the Squid access log will be written to syslog as local7.info
* ACL for the dmz source addresses
* ACL for the lan source addresses
* ACL that shows the base domain for centos updates
* ACL that defines the domain for our neighbor, UVM
* Rule that first denies all traffic to UVM
* Rule that allows the LAN to use http
* Rule that allows the DMZ to only have http access to centos.org
* * After you complete your squid configuration, make sure you enable and start the squid service.

                           **

**Proxy01 rsyslog client config**
* sending squid logs to log01 (/etc/rsyslog.d/sec350.conf)
* * user.notice @172.16.200.10
* * authpriv.* @172.16.200.10
* * local7.info @172.16.200.10
* restart rsyslog

                           **

**Configuring WKS-Linux to use Web Proxy in the DMZ**
* On LAN & setup, configure proxy settings:
* * HTTP proxy: 172.16.50.4
* * port 3128
* find LAN to DMZ port 3128/tcp traffic drop in Splunk:
* * index="remote-syslog" process=kernel host="fw01-sam" DPT=3128

                           **

* On fw01, create LAN-to-DMZ rule allowing:
* * destination address of proxy01 IP
* * destination tcp port for SQUID

                           **

* Allow traffic from DMZ-proxy01 to WAN
* Replace the existing or create new DMZ-to-WAN rule 15 on fw01 
* * allowing proxy access WAN using tcp:
* * * "proxy outbound", protocol tcp, source address 172.16.50.4
* wks-linux should be able to navigate to champlain.edu

Navigate to random site on wks-linux and show proxy record
* index="remote-syslog" reddit process="(squid-1)"

Test access to UVM.EDU
* should be ACCESS DENIED

                           **

**Lock Down LAN-to-WAN Firewall**
* Remove LAN-to-WAN rule that accepted everything

                           **

**Linux Updates**
* configure yum on both web01 and log01 to use DMZ based proxy server to communicate to centos.org for updated software
* * add your proxy address to the top of /etc/yum.conf on both web01 and log01
* * * #SEC350
* * * proxy=http://172.16.50.4:3128

                           **

* In /etc/yum.repos.d/CentOS-Base.repo,
* * comment out all mirrorlist lines
* * uncomment baseurl lines

                           **

* Do yum clean all and search for wiresahrk to test proxy config on both web and log:
* * yum clean all
* * yum search wireshark
* capture squid traffic of centos.org on splunk

***

[Next: Enterprise DNS](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-6-%7C-Enterprise-DNS)

[Back: Network Firewalls I](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-4:-Network-Firewalls-I)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)
[Next: Segmentation](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-3:-Segmentation)

[Back: Routing and DMZ](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-1:-Routing-and-DMZ)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

***

[Lab Guide](https://docs.google.com/document/d/1bB-WLedQnrjm49cN07ABJTCJkiwcEWIQnTJaUUmcbiQ/edit?usp=sharing)

Goals:
* Having web01 and fw01 send logs to log01 (syslog)
* install & configure splunk

Log Organization
On Log01:
* Make sure modload is re-commented in /etc/rsyslog.conf
* create new file in /etc/rsyslog.d called "03-sec350.conf" OR
* wget -c http://10.0.17.100/sec350-F19/03-sec350.conf

* Restart rsyslog
* sudo ls -lR --color /var/log/remote-syslog/

***

Web01 authpriv logging

* Sending authentication messages to log01 (syslog):
* * add authpriv.* below user.notice, add ip for syslog (no mask) at the end
* * * (file location: /etc/rsyslog.d)
* restart rsyslog

logs stored in /var/log/remote-syslog on log01

***

fw01 authpriv configuration
* configure vyos to send authentication messages from fw01 to log01 (syslog)
* * set system syslog host (ip of log01) facility authpriv level info

***

Splunk

* Copy Splunk from 10.0.17.100
* * wget -c http://10.0.17.100/sec350-F19/splunk-7.2.3.rpm
* install:
* * sudo rpm -ivh splunk-7.2.3.rpm

Starting Splunk
* cd /opt/splunk/bin
* sudo ./splunk start --accept-license
* ./splunk enable boot-start

***

Configure Log01 (syslog)'s firewall (NOT FW01)
* Allow 8000/tcp:
* * firewall-cmd --permanent --add-port=8000/tcp
* * firewall-cmd --reload

***

Adding Data to Splunk
* Settings->Data Inputs->Files and Directories->New Local File and Directory
* * "/var/log/remote-syslog"
* select source type OS->linux_messages_syslog
* segment 4 /var/log/remote-syslog/hostname
* new index "remote-syslog"

search
* index="remote-syslog"

Change data load:
* Click caution sign
* * change 5000 to 4000 for max indexing

***

enable SSH login on fw01
* set service ssh listen-address (address of fw01 WAN interface(10.0.17.28))
* search ssh logs:
* * index="remote-syslog" process=sshd "fw01-sam" OR "web01-sam"

***

[Next: Segmentation](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-3:-Segmentation)

[Back: Routing and DMZ](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-1:-Routing-and-DMZ)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)
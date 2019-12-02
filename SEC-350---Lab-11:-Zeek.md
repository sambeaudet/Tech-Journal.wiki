[Next: AppLocker](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-12:-Applocker)

[Back: OpenVPN](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-10---OpenVPN)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

***

**Downloading and Installing Zeek**
* cat /etc/netplan/50-cloud-init.yaml
* Interface 1 - DMZ 172.16.50.4
* Interface 2 - MGMT 172.16.200.13
* netplan apply
* zeek01-sam
* Reach internet

                   **

Reconfiguring system for cloud-init:
* dpkg-reconfigure cloud-init
* apt-get purge cloud-init
* mkdir backup
* mv /etc/cloud/ ~/backup
* mv /var/lib/cloud/ ~/backup/cloud-lib

                  **

Install ntp and verify date
* apt-get install ntp
* systemctl start ntp
* ntpq -p
* date

* apt update

                 **

**Installing Zeek**
* [Zeek Download](http://zeek.org/download/packages.html)
* sudo sh -c "echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_18.04/ /' > /etc/apt/sources.list.d/security:zeek.list"
* wget -nv https://download.opensuse.org/repositories/security:zeek/xUbuntu_18.04/Release.key -O Release.key

* sudo apt-key add - < Release.key
* sudo apt-get update
* sudo apt-get install zeek

                        **

Zeek files under /opt/zeek
Config files /opt/zeek/etc
logs /opt/zeek/logs

Configs and Applications:
* http://10.0.17.100/sec350-F19/zeek/

                       **

Open node.cfg
* Configure similar to [images](https://docs.google.com/document/d/1rtQ-OQvpCzLn6TFCR3DqSt0vrJUPm0o5Kbgj6d29_3k/edit)
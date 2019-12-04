[Next: Metasploit Lab -- MYSQL](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-6-1:-Metasploit-Class-Lab---MYSQL)

[Back: Password-Guessing](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-5-1:-Password-Guessing-Class-Activity)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***

[Lab Guide](https://docs.google.com/document/d/1dkwbbnDmsVRxJuNE8EDppOXKTfQA15p7_sHQwzPn5nE/edit)

***

[Guide to initializing metasploit on linux](https://docs.kali.org/general-use/starting-metasploit-framework-in-kali)

[Using the Database in Metasploit](https://www.offensive-security.com/metasploit-unleashed/using-databases/#Creds)

[Metasploit Modules and Locations](https://www.offensive-security.com/metasploit-unleashed/modules-and-locations/)
***
**Commands**

msfconsole

db_import

db_nmap

help

hosts

services

**Create Workspaces**
* Msf> workspace -a [name of worspace]
* Create workspace SEC335Summer2019

**db_nmap scan of Target1**
* db_nmap [IP]
* 'hosts' to view hosts
* 'services' to view services

                          **

**Part II**
Perform nmap scan outside metasploit
Import scan: (msf>:)
* db_import nameofscan.xml
* hosts

***
[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)
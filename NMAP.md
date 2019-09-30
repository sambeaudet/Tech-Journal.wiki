fping:
nmap 192.168.3.0/24 -g
* Will ping any live host found on the given network
NMAP Default Scan:
* nmap -sS 192.168.3.0/24(router ip address/netmask)

Nmap -sC (target 1 ip)

Smb-os-discovery
* OS, NetBIOS, workgorup, system time
nbstat: NetBIOS name: SEC335-TGT1

TCP Connect Scan:
* nmap -sT 192.168.3.0/24
FIN scan:
* nmap -sF (routerip/netmask)

Run a Syn-scan against a target list:
* Nmap -iL nmaphosts(filename) -sS -p 80(port#)

 
OS Detection:
* Nmap -O (*IP Address*) --osscan-limit

 
NMAP Category Scans
* -sC or --script
** Enables common scripts
--script-args ,  --script-args-file  ,  --script-help
--script-trace  ,  --script-updatedb

Output
* -oN
* * normal output
* -oX
* * XML output
 
 
NMAP scan example/Online Resources
* [Types of Scans](https://svn.nmap.org/nmap/zenmap/share/zenmap/config/scan_profile.usp)
* [Output](https://nmap.org/book/man-output.html)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)
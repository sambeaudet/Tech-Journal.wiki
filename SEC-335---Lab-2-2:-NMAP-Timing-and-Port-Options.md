[Next: NMAP Script Engine - Vulnerability Scanning](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---LAB-3-1:-NMAP-Script-Engine---Vulnerability-Scanning)

[Back: NMAP Capture](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-2-1:-NMAP-Capture)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***

[Lab Guide](https://docs.google.com/document/d/13LDl5iqSj6vf7JW4DyMJhQhaS4_nvvaIt7d9ui-SP8A/edit)

**Setup**
* Switch to bridged
* Make a list of live hosts on the network
* * nmap -sS -T5 [network]

***

**Hosts file**
* Make a txt file to house a list of IPs from the network scanned
* Do a TCP SYN Scan against the target list on TCP port 80:
* * nmap -iL [filename] -sS -p80

**OS Detection Scan**
* nmap -O [IP address] --osscan-limit

**Perform a comprehensive scan**
* nmap -iL [hostsfile] -sS -sU -T4 -v -p 1-10000

**Nmap scan for port services**
* nmap -iL [hostsfile] -p 2222,8009(or ports found in comprehensive scan) -sV

***

[Next: NMAP Script Engine - Vulnerability Scanning](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---LAB-3-1:-NMAP-Script-Engine---Vulnerability-Scanning)

[Back: NMAP Capture](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-2-1:-NMAP-Capture)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

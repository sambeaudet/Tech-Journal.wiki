[Next: Nessus Lab Prep](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-4-1:-Nessus-Prep)

[Back: NMAP Script Engine - Vulnerability Scanning](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---LAB-3-1:-NMAP-Script-Engine---Vulnerability-Scanning)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***

[Lab Guide](https://docs.google.com/document/d/1ReblBWh16iTbU2i3SEsTeRqhPrT3rRQ8GTsIK_UJRa8/edit)

**Setup OpenVAS Box**
* root/sec335test
* OpenVAS key on desktop
* Host only

                               **

**Targets**
* sec335admin/sec335test
* root/sec335test
* Host only
* Target 2:
* * start-apache
* * setup-sshd
* * start-vnc

                         **

**OpenVAS Scan**
* openvas-start
* netstat -nltp
* * note GSAD port
* Iceweasel:
* * https://127.0.0.1:gsadport
* * admin/OpenVAS key

                                   **

**Create two Target entries**
* name target for each server
* use Manual and enter the IP address
* select useful port

                                   **

**Add new Task**
* Name task
* select target
* select scan config (Full and Fast)
* Save and Run

                                    **

Regenerating Certificates:
* Link
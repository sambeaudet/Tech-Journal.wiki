Host-only network
* Openvas
* Target1
* Target2
Example services you can run:
* start-apache
* setup-sshd
* Start-vnc

openvas-start 
openvas-stop
Iceweasel
* Opens Greenbone Security Assistant - Iceweasel
* Open iceweasel and connect to https://127.0.0.1:gsad_port from_above

netstat -nltp should show your that the 
* openvasd, 
* openvasmd, and 
* gsad services 
are running - make note of the gsad port (probably 9392)

Target Configuration
* Server name/target name
* Manual → ip address of host/server/target
* Port options

Scan Configurations
* Shows different scanning methods
Adding Tasks
* Tasks → Add new Task
* Name task
* Select target
* Select scan config
* Scan

503 Service Temporarily Down
* Self-signed certs need to be regenerated
* Workaround:
* * Change time settings on vm
* * Guide for recreating certificates:
* * * https://success.alienvault.com/s/article/How-do-I-resolve-OpenVAS-expired-certificate-issues
* * * * All commands entered in CMD

Sort by file size
ls -S -l

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)
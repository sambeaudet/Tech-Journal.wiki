[Next: Nessus Activity 2](https://github.com/sambeaudet/Tech-Journal/wiki/Lab-4-3:-Nessus-Activity-2---Privileged-Scan)

[Back: Nessus Lab Prep](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-4-1:-Nessus-Prep)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***

[Lab Guide:](https://docs.google.com/document/d/1NpWoqIFUrc13Va1ZKtuXES7gXVpZc6tmIHMCuvHb4J8/edit?usp=sharing)

In this lab we used Nessus to run a vulnerability scan against our host-only network, scanning 2-3 targets within.

***

**Nessus Scan**
* Make sure on Host-Only
* Policies --> New --> Advanced Scan
* Name scan
* Discovery --> Host Discovery --> Uncheck "Test local host"
* Plugins --> Disable "Local Security Checks"
* * Only works if login is allowed
* Go to Scans and select the scan
* Add host-only network as target
* * Name Scan
* * Launch Scan

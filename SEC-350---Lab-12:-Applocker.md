[Next: Data Exfiltration](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350-Lab-13%3A-Data-Exfiltration/_edit)

[Back: Zeek](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-11:-Zeek)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

***

[Lab Guide](https://docs.google.com/document/d/1KlaZpTmWlF7tHqk_rp18Q65qPOYNzlF3ZO8ZPeNIr9Q/edit)

**Goals**
* Allow putty to work
* Disable installation and usage of Notepad++

**Installation**
* On DC under -adm user,
* * start Group Policy Management;
* * Create new OU "New Organizational Unit"
* * * name it AppLocker
* * Create a GPO for the OU and also name it AppLocker
* * edit new gpo
* * Go to Computer Configuration --> Policies --> Windows Settings --> Security Settings --> Application Control Policies --> Applocker

                       **

**AppLocker Rules**
* Create Default Rules for executables
* Create Executable Rules:
* * Deny
* * Users/Groups: Everyone
* * Publisher
* * Reference file: putty.exe
* * publisher exception: iexplore.exe
* * name rule "Block EXEs"
* Go back to AppLocker:
* * Configure Rule Enforcement
* * * check "Configured"
* * enforce this GPO on the OU; link it to the OU

                         **

**Enable Application Identity Service**
* (SRV01): service.msc --> Application identity --> start
* (BTV01): download Notepad++ from http://10.0.17.100

***

[Next: Data Exfiltration](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350-Lab-13%3A-Data-Exfiltration/_edit)

[Back: Zeek](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-11:-Zeek)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)
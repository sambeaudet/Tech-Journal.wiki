[Next: Target 1 and Payload Definitions](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-355---Assignment-6-1:-Target-1-and-Payload-Assignment)

[Back: Metasploit Lab -- MYSQL](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-6-1:-Metasploit-Class-Lab---MYSQL)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***
[Lab Guide](https://docs.google.com/document/d/1ebUoBI2r-jSfVuzrcQ_MKVYv5DGWXmVTfYAkoGs4PEM/edit?usp=sharing)

Find ports being used by Samba on Target 1
* services
* * 139
* * 445

Auxiliary scanner for SMB Version
* use auxiliary/scanner/smb/smb_version
* * CVE-2012-1182
* 

Target 1 uses Samba version 3.0.20
* valid exploits:
* * use exploit/multi/samba/usermap_script
* * * dll code injection for gaining shell
* * set a payload (unix netcat bind) to gain shell
* Start Wireshark and run exploit to capture traffic

[Lab Guide](https://docs.google.com/document/d/1ebUoBI2r-jSfVuzrcQ_MKVYv5DGWXmVTfYAkoGs4PEM/edit?usp=sharing)

***

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)
In this lab we performed a Privileged Nessus Scan against Target 1 of the private host only network. 
* This scan found numerous vulnerabilities in credentials, including weak SSH keys and poorly implemented UACs to directories and secured folders.

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

[Lab Guide](https://docs.google.com/document/d/1rtjghqUfK9ZBj46G_lEutwWqstAMVe6lChIMZXaqh90/edit?usp=sharing)

***

**Privileged Nessus Scan**
* Policies --> New Policy --> Advanced Scan --> Name Scan; Credentials*; 
* Host - SSH:
* * Authentication method "password"
* * sec335admin/sec335test
* save
Create new scan
* select new policy
* use target1's IP
* save and launch
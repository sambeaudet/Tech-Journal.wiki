[Next: Password-Guessing](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-5-1:-Password-Guessing-Class-Activity)

[Back: Nessus Activity 1](https://github.com/sambeaudet/Tech-Journal/wiki/Lab-4-2:-Nessus-Activity-1)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***

[Lab Guide](https://docs.google.com/document/d/1rtjghqUfK9ZBj46G_lEutwWqstAMVe6lChIMZXaqh90/edit?usp=sharing)

In this lab we performed a Privileged Nessus Scan against Target 1 of the private host only network. 
* This scan found numerous vulnerabilities in credentials, including weak SSH keys and poorly implemented UACs to directories and secured folders.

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
[Next: Metasploit Lab -- MYSQL](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-6-1:-Metasploit-Class-Lab---MYSQL)

[Back: Nessus Activity 2](https://github.com/sambeaudet/Tech-Journal/wiki/Lab-4-3:-Nessus-Activity-2---Privileged-Scan)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***

[Lab Guide](https://docs.google.com/document/d/1tJYhPbGcRQqOtT6Hql-5PZi0urn8YwrU9o6Ircw0Rug/edit?usp=sharing)

***

**Cewl**
* creates a wordlist from a html page that can be used to guess at usernames and passwords.
* cewl (ip) -m (minimum word length) -w (output file name)
* * creates a wordlist from the web page found
* cewl -h
* * for help
* [Manpage](http://manpages.ubuntu.com/manpages/bionic/man1/cewl.1.html)

**rsmangler**
* setting minimum and maximum word length and setting scan speed:
* * rsmangler -m 9 -x 12 -T --file (textfile that is being mangled) > mangledfilename.txt
* [Manpage](https://tools.kali.org/password-attacks/rsmangler)



**MEDUSA**
* Parallel Network Login Auditor/brute forcer
* [Manpage](https://www.irongeek.com/i.php?page=backtrack-r1-man-pages/medusa)
* medusa -h (target ip) -u (username) -P (password file) -M (module(*ssh*)) -n (port(*22))

**NCrack**
* Tool for network authentication cracking.
* checks for weak or default passwords and performs brute-force attacks
* * scan checks procure credentials against specified targets. 
* [Manpage](https://nmap.org/ncrack/man.html)

**Hydra**
* login cracker utilizing protocol attacks. 
* shows ease of gaining unauthorized access from remote to a system
* hydra -f (targetip) -l (username) -P (password file.txt) ssh
* [Manpage](http://www.irongeek.com/i.php?page=backtrack-r1-man-pages/hydra)


[Lab prep and results](https://docs.google.com/document/d/1tJYhPbGcRQqOtT6Hql-5PZi0urn8YwrU9o6Ircw0Rug/edit?usp=sharing)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)
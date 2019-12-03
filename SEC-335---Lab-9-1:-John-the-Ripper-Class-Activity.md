[Next: Insecure Direct Object Reference](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Assignment-9-1:-OWASP-Top-10-Lab-and-Homework-%22Insecure-Direct-Object-Reference%22)

[Back: Pen Test Review & Installing Backdoors](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-8-1:-Pen-Test-Review-and-Installing-Backdoors--Target-3-Lab-Assignment)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***

[Lab Guide](https://docs.google.com/document/d/1WR5xDQKjigif1zj8OQxrdTPZq4S364LltA7J8df9WPQ/edit)

Combine /etc/passwd and /etc/shadow file with "unshadow"
* unshadow /etc/passwd /etc/shadow > hash_list_to_crack.txt

Run JTR against new file:
* john hash_list_to_crack.txt

***

By default, goes through 3 modes in order:

Single-Crack: fast variations of username and other strings from passwd file

Wordlist-Crack: Uses default john password dictionary

Incremental: Brute-force – will typically run until stopped by user

***

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)
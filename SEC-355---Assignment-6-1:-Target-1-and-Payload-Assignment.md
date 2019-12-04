[Next: Shellshock Exploit Activity](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-7-1:-Shellshock-Exploit-Class-Activity)

[Back: Metasploit Lab -- SAMBA](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-6-2:-Metasploit-Class-Lab---SAMBA)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

***

[Lab Guide](https://docs.google.com/document/d/1uMipWjlmvN1085As6rnEtLT0ITKTuwa2sS5Q0KZyY-U/edit?usp=sharing)

Payloads
* Payloads are the modules/scripts that have been built specifically to exploit a particular vulnerability. It usually involves a transfer of weaponized data that is meant to cause damage upon execution following communication/transferral.

Payload Modules
* A payload is sent and executed via an exploit module, which can handle payload “singles”, which are small and self-contained, and involve tasks like adding a user.
* “Stagers” are payloads that utilize different/multiple “stages” or payload components that provide a greater range of exploitation ability.


Types of Payloads
* Meterpreter (Meta-Interpreter)
* * Performs dll(dynamic link library) injection so that a session is created between the host and the target.. Dll files contain operational code for Windows programs that can access the code simultaneously, making dll code injection attacks damaging. The application sits in the memory of a remote host leaving no trace on the actual hard drive of a system, making it hard to detect. 
* * Meterpreter executes an initial stager, like bind, reverse, findtag, or passivex. A stager like PassiveX helps in getting around outbound firewall rules. 
It utilizes reflective dll injection which allows the manipulation and creation of additional objects or data within the script. 
* * Utilizing different types of payload attacks is made possible, but as opposed to issueing single, specific payloads, there are still chances of triggering alarms and logs. There are also system measures that can detect code execution from system memory, like DEP, so newer motherboards/CPUs will be more capable of detecting and preventing these attacks.

* PassiveX
* * Payload capable of getting around restrictive outbound firewalls by using ActiveX controls (plugins)  to create a hidden instance of internet explorer. ActiveX controls are provided by microsoft that offer services for Internet explorer and other windows applications such as monitoring plugins, and are inherently insecure and easy to break into and steal control of, hence PassiveX.
* * PassiveX can be utilized by other payloads like meterpreter, which is capable of utilizing multiple kinds of plugins. PassiveX is only effective as long as a host has ActiveX controls enabled.

* NoNX
* * CPUs like intel have a security measure to prevent the host system from viruses or malicious threats. DEP helps to prevent code injection from system memory, like how meterpreter works. It essentially monitors system memory usage and checks for irregularities, ultimately preventing any code from executing within the CPU. NoNX payloads are meant to detect DEP and behaviorally adapt to avoid detection.
* * Execution of NoNX is useful for performing attacks that have outdated chipsets with vulnerable DEP measures or systems without any similar monitoring of system memory usage, and is thus easily detectable when attempted to be used on an invulnerable system. NoNX can be utilized by meterpreter, however is still susceptible to the same alarm-triggering.

***

Sources

https://www.offensive-security.com/metasploit-unleashed/payloads/
https://www.tutorialspoint.com/metasploit/metasploit_payload.htm
https://metasploit.help.rapid7.com/docs/working-with-payloads
https://www.offensive-security.com/metasploit-unleashed/payload-types/
http://silentmalik.blogspot.com/2014/09/payload-basics-continuation-of.html
https://doubleoctopus.com/security-wiki/threats-and-tools/meterpreter/
https://whatis.techtarget.com/fileformat/DLL-Dynamic-link-library-file
https://www.howtogeek.com/162282/what-activex-controls-are-and-why-theyre-dangerous/
https://www.dell.com/support/article/us/en/04/sln288643/what-is-data-execution-prevention-dep?lang=en
https://amriunix.com/post/cve-2007-2447-samba-usermap-script/
https://www.grc.com/port_139.htm

***

[Next: Shellshock Exploit Activity](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-7-1:-Shellshock-Exploit-Class-Activity)

[Back: Metasploit Lab -- SAMBA](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-335---Lab-6-2:-Metasploit-Class-Lab---SAMBA)

[back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC335-F19)

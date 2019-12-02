[Next: OpenVPN](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-10---OpenVPN)

[Back: Enterprise DNS](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-6-%7C-Enterprise-DNS)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

***
[Lab Guide](https://docs.google.com/document/d/1HpHIXU0ZlgatGNOWeSi155olOmXFeQpwHukyyh0t9j0/edit)

**Goals**
* Configure CA, sign and deploy a certificate for web01

                             **

**CA**
* SEC350-MGMT
* 172.16.200.12
* ca-yourname, sudo user, disable remote root

**Part #1 - Requirements before moving forward**
* Configure fw-mgmt
* move srv01 and syslog01 to mgmt
* Install Splunk on syslog01
* Reconfigure web01, edge01, and fw-mgmt to send logs to syslog01

                             **

* Firewall Configurations:
* * Allow all MGMT servers access to the Internet
* * Allow DMZ and LAN to ping syslog01
* * Allow DMZ and LAN networks to send their logs to syslog01
* * Allow edge01 and fw-mgm1 to send their logs to syslog01
* * Allow srv01 access to Splunk on syslog01 (but no one else)
* * Create a rule to restrict access to splunk to just srv01
* * * needs a firewall-cmd "rich rule"
* * Allow srv01 to SSH to DMZ based servers

                            **

**Part #2 - Creating a Standalone CA on ca01**
* /etc/pki/tls/misc as root;
* ./CA -newca
* * US; Vermont; Burlington; Champlain College; SEC350; ca01-sam; Defaults

**Web01 Certificate Signing Request (CSR)**
* SSH into web01 from srv01
* Create a **private key** with passphrase
* * openssl genrsa -aes256 -out web01.secure.key
* Create another key from secure.key but without a passphrase:
* * openssl rsa -in web01.secure.key -out web01.key

                         **

* web01.key should **never** leave web01 -- only public keys

                         **

Create a CSR to be sent to CA
* openssl req -new -key web01.key -out web01.csr
* observe contents of csr and key:
* * openssl req -in web01.csr(/key) -noout -text

                         **

**Signing the CSR**
* Transfer CSR file to /etc/pki/CA/newcerts on ca01-sam
* Sign the request:
* * openssl ca -in web01.csr -out web01.cert

                         **

Copy over certificate portion of signed cert from CA to web01
* Make a copy of the cert somewhere, and delete everything before "begin cert" and after "end cert"
* transfer back to web01

                         **

Obtain CA's public key so browser trusts certs issued by the CA. 
* copy over CA's public key section from CA to web01 (found in /etc/pki/CA/cacert.pem:
* * same as before -- make a copy of cacert.pem to /root and delete all lines until BEGIN CERTIFICATE
* * copy to web01
* examine cacert.pem on web01:
* * openssl x509 -in cacert.pem -noout -text

                         **

**Web01 ssl**
* yum install mod_ssl
* configure web server on web01 to use new web01 cert
* * create locked-down dir to store web01's private-key and public certificate
* * * sudo mkdir /etc/httpd/ssl
* * * sudo mv cacert.pem web01.cert web01.key /etc/httpd/ssl/
* * change permissions of ssl directory as root user:
* * * sudo -i; chown -R root:apache /etc/httpd/ssl
* * * chown 640 /etc/httpd/ssl/*

                              **

* Modify ssl config file on web01 (/etc/httpd/conf.d/ssl.conf) to reference new certificate and key locations
* uncomment SSLCertificateChainFile
* * [See images](https://docs.google.com/document/d/1Zti8eFMEnORynoUnR-5yvbsM7u1z1WN0TtJqzjAn3hk/edit)

                        **
Link new directory with Apache config files:
* ls -lZ /etc/httpd/ssl
* restorecon -R /etc/httpd
* ls -lZ /etc/httpd/ssl
* * restart httpd
                       
                       **

* Adjust web01's firewall to allow https
* Navigate to https://172.16.50.5 through a browser on srv01

                      **

**Trust the CA on wks01 or mgmt01**
* Manage computer certificates -- Control Panel App
* import cacert.pem into Trusted Root Certification Authorities Certificate Store
* * adjust .pem extension if need be

                     **

**Hostname Mismatch**
* add entry to hosts file on srv01 (Windows\System32\drivers\etc)
* * 172.16.50.5          web01-sam (at end of file)
* * or **install a dns server on srv01**

                     **

Change SSH server port on CA to 2022 and lock CA down so only SRV01 in management can access it using a **non root user**
* adjust local firewall rules
* adjust ssh configurations (selinux)

***

[Next: OpenVPN](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-10---OpenVPN)

[Back: Enterprise DNS](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-6-%7C-Enterprise-DNS)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

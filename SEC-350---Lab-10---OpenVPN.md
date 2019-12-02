[Next: Zeek](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-11:-Zeek)

[Back: Enterprise PKI Lab](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-9-%7C-Enterprise-PKI-Lab)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

***
[Lab Guide](https://docs.google.com/document/d/1iJQJ_UxH0CblTsZY-wK3jCFpcXN_HV13bo1xWXp4RPA/edit)

**Goals**
* Use OpenVPN along with Certificates from CA

                         **

**Firewall Warmup with ADDS**
* add AD/DS to srv01, promote to DC, sam.local
* add domain regular and admin user
* sign in as admin
* Create A and PTR records
* Create firewall rules for btv01 on LAN to join and login to ADDS running on srv01 on the MGMT network
* * Create protocol group lists

                        **

**OpenVPN**
* Create a Certificate Revocation List (CRL)
* * cd /etc/pki
* * echo 1000 > CA/crlnumber
* * openssl ca -gencrl

                       **

**Create CSR and Keypair on fw01 (edge)**
* Enable ssh access from LAN 
* * set service ssh listen-address 172.16.150.2
* ssh vyos@fw01-sam
* sudo -i
* pwd (/root)
* mkdir cert; cd cert
* openssl req -new -newkey rsa:2048 -nodes -keyout fw01-sam.key -out fw01-sam.csr
* * transfer CSR from fw01 to newcerts on CA

                      **

Sign the CSR: (on CA)
* (in newcerts, where CSR should be:) openssl ca -in fw01-sam.csr -out fw01-sam.cert
* * Transfer the signed cert back to fw01,send a copy of the ca certificate (cacert.pem) back as well to /root/cert

                     **

On fw01 in /root/cert,
* create a file containing cryptographic parameters for openVPN (example dh2048.pem):
* * openssl dhparam -out dh2048.pem 2048
* root/cert should have:
* * cacert.pem, dh2048.pem, fw01-sam.cert, fw01-sam.csr, fw01-sam.key
* * * copy cacert.pem, dh2048.pem, fw01-sam.cert and fw01-sam.key to /config/auth

                    **

**Create the OpenVPN vtun0 interface**
* set interfaces openvpn vtun0 mode server
* set interfaces openvpn vtun0 persistent-tunnel
* set interfaces openvpn vtun0 protocol udp
* set interfaces openvpn vtun0 server push-route 172.16.150.0/24
* set interfaces openvpn vtun0 server subnet 172.16.99.0/24

                          **

* set interfaces openvpn tls ca-cert-file /config/auth/cacert.pem
* set interfaces openvpn tls cert-file /config/auth/fw01-sam.cert
* set interfaces openvpn tls dh-file /config/auth/dh2048.pem
* set interfaces openvpn tls key-file /config/auth/fw01-sam.key

                        **


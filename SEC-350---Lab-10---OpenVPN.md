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

**Create Zone and firewalls for new interface**
* set zone-policy zone DMZ;LAN;VPN;WAN
* set firewall name DMZ-to-VPN; VPN-to-DMZ; LAN-to-VPN; VPN-to-LAN;

                       **

**Provisioning VPN Clients**
* create a cert and private key, and provide a package for the client to use
* On CA, create a directory for rw01's certificates.
* Create both key (rw01.pem or rw01.key) as well as the csr
* * (CA01): cd /etc/pki/CA
* * mkdir -p vpn/rw01
* * cd vpn/rw01
* * openssl req -new -nodes -keyout rw01.pem -out rw01.csr
* sign rw01's CSR on CA  
* * openssl ca -in fw01-sam.csr -out fw01-sam.cert

                       **

Zip rw01's directory with a password and transfer it to 10.0.17.100 via scp:
* (CA01): cd /etc/pki/CA/vpn/rw01
* cp /etc/pki/CA/cacert.pem .
* cd ..
* ls rw01/
* zip -er client_keys.zip rw01
* scp client_keys.zip sam.beaudet@cyber@10.0.17.100:
* ssh sam.beaudet@cyber@10.0.17.100 ls

                      **

**Configure VPN Client (rw01)**
* (rw01): scp sam.beaudet@cyber@10.0.17.100:~/client_keys.zip .
* unzip client_keys.zip

                     **

**Create a new + Connection**
* VPN Connection "VPN-to-SEC350"
* WAN IP (10.0.17.28) of fw01 as VPN gateway 
* CA certificate: cacert.pem
* User certificate: rw01.cert
* User private key: rw01.pem

                    **

* VPN Connections --> VPN-to-SEC350
* ifconfig tun0

While SSH'd in vyos,
* show openvpn server status

***

[Next: Zeek](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-11:-Zeek)

[Back: Enterprise PKI Lab](https://github.com/sambeaudet/Tech-Journal/wiki/SEC-350---Lab-9-%7C-Enterprise-PKI-Lab)

[Back](https://github.com/sambeaudet/Tech-Journal/wiki/SEC350-F19)

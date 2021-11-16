## Pre-Reqs
### MGMT01
* Enable RDP from Server Manager
### CA
* Create a Certificate Revocation List
```
cd /etc/pki/
echo 1000 > CA/crlnumber
openssl ca -gencrl
```
## FW01
### Create CSR/Keypair on fw01
* Enable SSH to FW01
```
set service ssh listen-address 172.16.150.2
```
* SSH into VYos and issue the following:
```
sudo -i
cd /root
mkdir cert; cd cert
openssl req -new -newkey rsa:2048 -nodes -keyout fw01-sjohnson.key -out fw01-sjohnson.csr
```
* Enter the required fields.
* SCP the .csr to CA and sign it there. 
* Send the .cert file and the cacert.pem file back to FW01. 
* Create dh2048.pem
```
openssl dhparam -out dh2048.pem 2048
```
* Copy the cacert.pem, dh2048.pem, fw01-sjohnson.cert, and fw01-sjohnson.key files to /config/auth.

### Create vtun0 interface
* Create a new openvpn interface with the follwoing options:
  * name: vtun0
  * mode: server
  * persistent-tunnel
  * protocol udp
  * server
    * push-route 172.16.150.0/24
    * subnet 172.16.99.0/24
  * tls
    * ca-cert-file
    * cert-file
    * dh-file
    * key-file

### Configure Interface
* Add Zones and firewalls for new interface:
  * zone VPN
  * Firewalls: VPN-to-DMZ, VPN-to-LAN, LAN-to-VPN, DMZ-to-VPN
  * Add rules so the VPN can ssh to CA and RDP to MGMT. 

## CA
### Provision Client
* Create a directory for RW01 certs
* Use the openssl command above to create a .csr and .key for rw01
* Sign the .csr
* Securely transfer the package to RW01
```
cp /etc/pki/CA/cacacert.pem .
cd ../
zip -er client_keys.zip rw01
scp client_keys.zip ACCOUNT@cyber@10.0.17.3:
```
## RW-01
### Pull down key files
* Pull down the key zip file:
```
scp ACCOUNT@cyber@10.0.17.3:~/client_keys.zip .
uzip client_keys.zip
```
### Create new Connection
* In the network settnigs, hit the plus sign. 
  * Choose OpenVPN from the dropdown. 
  * Set up the Connection:
    * Name: VPN-To-SEC350
    * VPN Tab
      * Gateway: 10.0.17.50
      * Type: TLS
      * Ca cert: cacert.pem
      * User cert: rw01.cert
      * Private key: rw01.pem

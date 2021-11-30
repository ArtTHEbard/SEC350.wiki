## Pre-Reqs
### FW01
* Ensure that DMZ-to-Wan allows outbound traffic.
* WAN-to-DMZ needs to accept established. 

## IDS
### Zeek
* Config the box
  * Two Net adapters (DMZ, LAN)
  * Set Hostname
  * Add user
  * Set Ip addresses
* install NTP
```
apt-get update && apt-get install ntp
systemctl start ntp
ntpq -p
date
```
* Reconfigure system for clound-init
```
# dpkg-reconfigure cloud-init
# apt-get purge cloud-init
# mkdir backup
# mv /etc/cloud/ ~/backup
# mv /var/lib/cloud/ ~/backup/cloud-lib

```
* Install Zeek
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_20.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list

curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_20.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null

sudo apt update

sudo apt install zeek-lts
```
* Accept defaults
* Useful info
  * All zeek files will be under the path: /opt/zeek
  * All configurations will be under the directory: /opt/zeek/etc
  * All log files will be under the directory: /opt/zeek/logs
* Open /opt/zeek/etc/node.cfg, comment out the [zeek] section, Uncomment the Logger, manager, proxy-1, worker-1, and worker-2 sections, and replace localhost with the system hostname. 
* Open the /opt/zeek/etc/networks.cfg 
  * Comment out all the Private IP spaces
  * Fill in the DMZ and LAN information
    * 172.16.50.0/29      SEC-350-DMZ
* Change Zeek logs retention policy
  * grep LogRotation /opt/zeek/etc/zeekctl.cfg results in 86400
* Add Zeek to the Environment variable file. 
  * export PATH=$PATH:/opt/zeek/bin
### Zeek Control
* Enter Zeek Control: zeekctl
* deploy Zeek: deploy
* Check status of zeek: status
## PreReqs
### Web01
* Permanently allow ICMP through the Web01 firewall (firewall-cmd)
* Install vsftpd as a FTP server
  * allow ftp through firewall. 
### Fw01
* Allow ICMP DMZ-to-LAN and LAN-to-DMZ
* Allow FTP (port 21) to web01 from LAN-to-DMZ

## SNORT
### Zeek Server
* Install snort
  * apt install snort
  * set listen interface to ens160
  * set home_net to 172.16.50.0/29
* Verify that this info appeaers in /etc/snort/snort.debian.conf
* Edit snort.conf
  * in Step 1, ensure that the ipvar HOME_NET = 172.16.50.0/29
* Edit /etc/snort/classification.config
  * Add to end of file: `config classification: SEC350-event, SEC350 Test Event,1`
* Test
  * `sudo snort -T -i ens160 -c /etc/snort/snort.conf`

## Create Snort Rules
* Edit /etc/snort/rules/local.rules
* Start Snort: `sudo snort -A console -1 -c /etc/snort/snort.conf -i ens160`

### Test Alert
* `alert icmp any any -> 172.16.50.5 any (msg:”Web01 ICMP Test”; sid:1000001; rev:1; classtype:SEC350-event;) `

### HTTP from WKS to Web01
* `alert tcp 172.16.150.50 any -> 172.16.50.5 80 (msg:"WKS01 is connecting"; sid:1000002; rev:1; classtype:SEC350-event;)

### Log failed FTP login
* `alert tcp 172.16.50.5 21 -> any any (msg:"Failed FTP Login"; content:"530 Login incorrect"; sid:100003; rev:1; classtype:SEC350-event;)
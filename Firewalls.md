## Basic Firewall Creation Loop
### Create Zone
* `set zone-policy zone WAN interface eth0`
### Create firewall
* `set firewall name DMZ-to-WAN default-action drop`
* `set firewall name WAN-to-DMZ default-action drop`
  * One firewall per direction per interface
    * 3 zones, six firewalls
* Configure Logging:
  * set firewall name DMZ-to-WAN enable-default-log
### Assign the firewalls to the zones
  * `set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ`
  * `set zone-policy zone DMZ from WAN firewall name DMZ-to-WAN`
### Create rules
* Allow HTTP traffic
  * `set firewall name WAN-to-DMZ rule 10 action accept`
  * `set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
  * `set firewall name WAN-to-DMZ rule 10 destination port 80
  * `set firewall name WAN-to-DMZ rule 10 protocol tcp
  * `set firewall name WAN-to-DMZ rule 10 description "Allow WAN access to Web01 HTTP"
* Allow Logging traffic
  * `set firewall name DMZ-to-LAN rule 10 action accept`
  * `set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
  * `set firewall name DMZ-to-LAN rule 10 destination port 514
  * `set firewall name DMZ-to-LAN rule 10 protocol udp
  * `set firewall name DMZ-to-LAN rule 10 description "Allow Logging from Web01"
* Allow established connections
  * `set firewall name DMZ-to-WAN rule 1 action accept`
  * `set firewall name DMZ-to-WAN rule 1 state established enable`
* Delete a rule:
  * `delete firewall name...`
***
Established Firewalls:
### FW01
* DMZ-to-WAN
* WAN-to-DMZ
* DMZ-to-LAN
* LAN-to-DMZ
* LAN-to-WAN
* WAN-to-LAN
### fw-mgmt
* LAN-to-MGMT
* MGMT-to-LAN
***

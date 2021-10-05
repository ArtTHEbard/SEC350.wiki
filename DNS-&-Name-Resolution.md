## MGMT-01
### Add DNS Role
* In the Add Roles and Features section, enter the Roles Wizard
  * Select Role Based Install
  * Select MGMT-01 as the server
  * In Server Roles, select "DNS Server"
  * Select Install and close the window. 
### Create DNS Setup
* Under the Server Dashboard, select the MGMT01 server and enter the DNS Manager.
* Right Click and select "Configure a DNS Server..."
  * Select "Create a forward lookup zone)
  * Select "This server maintains the zone"
  * Name the zone "sec350.local"
  * In the Zone File page, create a new file, type sec350.local.dns, select "Next"
  * Configure forwarding to the LAN firewall address (172.16.150.2)
* Right Click on the Reverse Lookup Zones and select New Zone.
  * Select Primary Zone
  * Select IPv4
  * Enter "172.16.200"
  * Finish the rest of the default settings. 
### Create DNS Records
* A Records
  * Right Click and select "New Host (A or AAA)"
  * Enter the hostname and Ip address. Repeat for all hosts. 
* PTR
  * Right Click in the Reverse zone and select "New Pointer"
  * Enter the last octet of the IP address, and the hostname with .sec350.local attached. 
  * Repeat for all zones and hosts in those zones. 
    * 172.16.50.0
      * .3
      * .4
    * 172.16.150.0
      * .2
      * .51
### Configure Hosts to use DNS
* MGMT01
  * In the Adapter Options, change the DNS location to MGMT01
* Firewalls
  * fw-mgmt
    * Create a LAN-to-MGMT rule to allow destination udp 53 to 172.16.200.11
    * Adjust DNS forwarding
      * `set service dns forwarding domain sec350.local server 172.16.200.11`
  * fw01
    * Create a DMZ-to-LAN rule to allow destination udp 53 to 172.16.200.11
    * Create a LAN-to-DMZ to allow source 172.16.200.11 with udp 53
    * Adjust DNS forwarding
      * `set service dns forwarding domain sec350.local server 172.16.200.11`
* Change Rsyslog Configs to hostnames
First step is to route the machines, change hostname, and add sudo users. 
### Routing Networks:
* RW01: WAN 10.0.17.28
* FW01
  * 1: WAN 10.0.17.128
  * 2: DMZ 172.16.50.2
  * 3: LAN 172.16.150.2
* Web01: DMZ 172.16.50.3
* Log01: Start on DMZ 172.16.50.5, move to MGMT Network. 
* Wks01: LAN 172.16.150.50
* FW-MGMT: MGMT 
### RW01
  * Sudo user: adduser sjohnson, usermod -aG sudo sjohnson
  * Change hostname: hostnamectl set-hostname Name, reboot. 
  * In order to set a static IP address in Ubuntu, edit the /etc/netplan/CONFIGFILENAME.yaml
    * Add lines to the file to look like this:
    * Reference this [file.](https://github.com/ArtTHEbard/SYS265/blob/main/Ubuntu/networkconfig)
    * After this file is configured, use the command `netplan apply`
  * Set a static route to the DMZ: Edit the connection properties in Ubuntu settings
    * add a route under the IPV4 Settings tab and using the Routes button. 
    * Use the DMZ gateway and network info. 
### FW01
  * Setting hostname: configure, set system host-name NAME, commit, save, exit
  * Interface assignment:
    * Check to see if interfaces have dhcp enabled. If so, run: delete interfaces ethernet INTER address dhcp
    * set interfaces ethernet INTER address ADDRESS
    * set interfaces INTER description "", commit, save, exit. 
  * Set Gateway and DNS for WAN: set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
    * set system name-server 10.0.17.2
    * commit, save
  * Configure NAT Forwarding
    * configure
    * set nat source rule 10 description “NAT FROM DMZ to WAN”
    * set nat source rule 10 outbound-interface eth0
    * set nat source rule 10 source address 172.16.50.0/29
    * set nat source rule 10 translation address masquerade
    * commit
    * save
  * NAT destination rules
    * 
  * Configure DNS Forwarding
    * set service dns forwarding listen-address 172.16.50.2
    * set service dns forwarding allow-from 172.16.50.0/29
    * commit
    * save

### Web01
  * Change Hostname, add sudo user, reboot. 
  * Network: 
    * edit /etc/sysconfig/network-scripts/'network adapter'
    * To set to static:
      * Change BOOTPROTO to static
      * Add the following fields: IPADDR, PREFIX, GATEWAY, DNS1, DNS2 to match your network environment. 
    * Example: [DHCP Network File](https://github.com/ArtTHEbard/SYS265-Final/blob/main/DHCP/ifcfg-ens192)
    * Restart the network: `systemctl restart network`
  * Configuring httpd
    * yum -y install httpd, systemctl start httpd
    * Add firewall ports: firewall-cmd --add-service http --permanent, firewall-cmd --reload
  * Configure rsyslog client: Create the file: /etc/rsyslog.d/sec350.conf. File contains: "user.notice @172.16.50.5" Restart Rsyslog. 
    * Test: sudo systemctl restart rsyslog, logger -t test TESTFROMWEB01TOLOG01
    * (On Log01): sudo tail -f /var/log/messages
    * Message should appear on log. 
  

### Log01
 * Change Hostname, add sudo user, reboot. 
  * Network: 
    * edit /etc/sysconfig/network-scripts/'network adapter'
    * To set to static:
      * Change BOOTPROTO to static
      * Add the following fields: IPADDR, PREFIX, GATEWAY, DNS1, DNS2 to match your network environment. 
    * Example: [DHCP Network File](https://github.com/ArtTHEbard/SYS265-Final/blob/main/DHCP/ifcfg-ens192)
    * Restart the network: `systemctl restart network`
  * Configure Rsyslog
    * Allow ports 514/TCP and 514/UDP through the Firewall
    * edit the /etc/rsyslog.conf file to receive traffic over prots 514 tcp and udp. 
      * Uncomment the lines under UPD and TCp syslog reception. 
      * Restart Rsyslog
 

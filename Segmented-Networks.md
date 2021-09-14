## WKS1
### Create a new named user in Powershell:
```
$Password = Read-Host -AsSecureString
```
  * Type Password
```
New-LocalUser "NEW_ACCOUNT_NAME" -Password $Password -FullName "USER_FULL_NAME" -Description "DESCRIPTION"
Add-LocalGroupMember -Group "Administrators" -Member "deployer"
```
### Edit System info
* In the Network and Sharing center, input the correct IP information. 
  * Ip Address: 172.16.150.50
  * Netmask: 255.255.255.0
  * Gateway: 172.16.150.2
  * DNS: 172.16.150.2
* change the hostname in the System Info page. 
  * wks1-sjohnson
* Restart

## FW01
### Create LAN Rules and DNS Forwarding
* [Guide](https://github.com/ArtTHEbard/SEC350/wiki/Routing-and-DMZ#fw01)
  * Create NAT Rule 15. DO NOT REUSE RULE NUMBERS. 
### Create Static route to LAN and MGMT from DMZ
* `set protocols static route 172.16.200.0/28 next-hop 172.16.150.3`

## FW-mgmt
### Networking:
* Set interfaces eth0 to LAN and eth1 to MGMT, and change the hostname. 
* Use [Guide](https://github.com/ArtTHEbard/SEC350/wiki/Routing-and-DMZ#fw01) to configure firewall with these addresses:
  * eth0: 172.16.150.3/24
  * eht1: 172.16.200.2/28
  * Gateway next-hop and name server to 172.16.150.2
### NAT and DNS Forwarding
  * Use the above guide for NAT commands.
    * Rule 10
    * descrption: NAT from MGMT to LAN
    * outbound-interface: eth0
    * source address 172.16.200.0/28
    * translation address masquerade
  * DNS Forwarding info
    * listen address: 172.16.200.2
    * allow from 172.16.200.0/28
### Configure Remote logging. 
* Enable enhanced logging on VYOS:
  * `configure`
  * `set system syslog host 172.16.200.10 facility authpriv level info`
  * `commit`
  * `save`


## Log01
### Change Network Location
* Move Log01 to the MGMT Network:
  * edit /etc/sysconfig/network-scripts/'network adapter'
  * IP: 172.16.200.10/28
  * Gateway: 172.16.200.2
  * DNS: 172.16.200.2
  * systemctl restart network
### Change Logging Information
* Web01
  * change Ips in /etc/rsyslog.d/sec350.conf file to 172.16.200.10.
  * Restart rsyslog
* FW01
  * set system syslog host 172.16.50.5 facility authpriv level info

## MGMG01
* Go through the standard installation steps for Windows Server.
### Network Information and user in sconfig
* Admin User: sjohnson-adm
* Hostname: mgmt01-sjohnson
* IP: 172.16.200.11
* Netmask: 255.255.255.240
* Gateway & DNS: 172.16.200.2
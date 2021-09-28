# Additional FW setup
## FW01
### Add Kern Facility
* `set system syslog host 172.16.200.10 facility kern level debug`
* Commit and Save
* Once this is done, kernel logs should be found in log01 and in Splunk. 
### Allowing NTP
* Using earlier Rule guide:
  * DMZ-to-WAN
  * source address: 172.16.50.3
  * source port: 123
  * protocol: udp
* enable established connections WAN-to-DMZ
### Add Proxy Rules
* LAN-to-DMZ rule
  * destination address 172.16.50.4
  * destination port 3128

## Proxy01
### Configuration
* SEC350-DMZ network
* 172.6.50.4/29
* Named sudo user
* Send syslog to log01
* Create a temp firewall rule to allow Proxy to access the internet.
### Squid
* Install Squid
  * yum install squid
* Add local firewall rule
  * `firewall-cmd --add-service squid`
* Configure
  * edit the /etc/squid/squid.conf file
  * Make a backup first
  * OR pull the school file: `wget  http://10.0.17.3/sec350/sec350-squid.conf`
* Restart and enable squid
### Push Logs
* Set Proxy logs to send to log01
  * Add sec350.conf to /etc/rsyslog.d
  * user.notice, authpriv.*, local7.info all to 172.16.200.10

## wks1
### Set to use DMZ Proxy
* In the Proxy Settings, 
  * Manual Config
  * Proxy IP: 172.16.50.4
  * Proxy Port: 3128
## Additional Network Lockdown
### LAN-to-WAN fw01
* Enforce a state established enable rule
### Change Yum pull to Proxy
* On web01 and log01
  * add `proxy=http://172.16.50.4:3128` to the top pof `etc/yum.conf`
  * Comment out all mirrorlists in the `/etc/yum.repos.d/CentOS-Base.repo` file. Uncomment the BaseURL line.
  * run `yum clean all`
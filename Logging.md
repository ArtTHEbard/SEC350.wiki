The next step is to configure logging services. 

## Log01
### Enhanced Logging with Rsyslog
* Recomment the UDP and TCP log sections on /etc/rsyslog.conf. Restart Rsyslog.
* Pull the Rsyslog file down from the SEC350 Server: `wget http://10.0.17.3/sec350/03-sec350.conf`. Restart Rsyslog
* Test the new Rsyslog config **On WEB01**: `logger -t Test from web01`.
* View the contents of /var/log/remote-syslog/.  The file should contain the contents of the test message. 
* Test the Web01 Enhanced logging:
  * On RW01, SSH to Web01, and fail the password once before signing in. 
  * ON Log01, the /var/log/remote-syslog/web01-sjohnson/ directory will have a file will log the failure. 
* Install the tree package: yum -y install tree
  * Notice how Rsyslog captures all logins, sudo access, ssh access, and system messages.

### Splunk
* Copy down the Splunk Install file: `wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm`
* Install: `rpm -ivh splunk-8.0.5.rpm`
* Start Splunk: `cd /opt/splunk/bin`, `./splunk start --accept-license`, `./splunk enable boot-start`
* Add Splunk WebUI to Firewall: `firewall-cmd --permanent --add-port 8000/tcp`, `firewall-cmd --reload`
***
* Connect to the Splunk Webserver (http://172.16.50.5:8000) to continue:
### Adding Splunk Data
* Navigate to Settings -> Data Inputs -> Files and Directories -> New Local File and Directory. 
  * For file directory name: /ver/log/remote-syslog
  * Select Continuous Monitor
  * Source type: linux_messages_syslog
  * App content: Apps Browser
  * host: Segment in Path: 4 
  * Create new index
* Select Start Searching. All the Rsyslog files and logs are now visable. 
* From RW01, try a layer ssh to fw01 then web01 and check out the logs. 

## Web01
### Enhanced Logging with Rsyslog
* To enable enhanced logging, add `athpriv.*   @172.16.50.5` to the /etc/rsyslog.d/sec350.conf file. 
* restart Rsyslog.
 
## Fw01
### Enhanced Logging with Rsyslog
* Enable enhanced logging on VYOS:
  * `configure`
  * `set system syslog host 172.16.50.5 facility authpriv level info`
  * `commit`
  * `save`
* Do a few test logins and failures to establish logging capability. 
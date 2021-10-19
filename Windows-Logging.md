## Logging on Windows

### LOG01
* Configure Firewall to receive TCP data on port 514
  * firewall-cmd --add-port 514/tcp --permanent
* In Splunk
  * Settings-Data Inputs-TCP-New Local TCP
    * Port 514
    * Source Typer: Structures->_json
    * Create Index

### MGMT01
* Enforce Proxy
  * In proxy Settings
    * Address 172.16.50.4, Port 3128
    * Use except for: 172.16.200.10
    * Check the Dont use proxy for local box. 
* Pull down nxlog
  * “wget 10.0.17.3/sec350/nxlog-ce-2.11.2190.msi -outfile “nxlog-ce-2.11.2190.msi”
* Grab the updated .conf file from 10.0.17.3/sec350
* Set nxlog to run automatically in Services. 
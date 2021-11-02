### Disable SSH root login
* Open the /etc/ssh/sshd_config file in your preferred text editor (nano, vi, etc.).
  * Locate the following line:
    * PermitRootLogin yes
  * Modify the line as follows:
    * PermitRootLogin no
* Add the following line. Replace username with the name of the user you created in the previous procedure:
    * AllowUsers username
* service sshd restart

### Create New CA
* Navigate to `/etc/pki/tls/misc`
* Run `./CA -newca`
* enter the required info. 
* CA is now at /etc/pki/CA/cacert.pem

### Update firewall
* Update the LAN-to-DMZ firewall:
  * Action accept
  * Destination port 22
  * Protocol tcp
### Create a Private Key on Web01
* `openssl genrsa -aes256 -out web01.secure.key`
* Remove the password:
  * `openssl rsa -in web01.secure.key -out web01.key
### Create CSR
* `openssl req -new -key web01.key -out web01.csr`
* View CSR `openssl req -in web01.csr -noout -text`
### SCP CSR from web01 to ca01
* `scp sjohnson@172.16.50.5:/home/sjohnson/web01.csr .`
* `scp web01.csr sjohnson@172.16.150.12:`
### Register the CSR
* Move CSR to `/etc/pki/CA/newcerts`
* Sign the CSR: `openssl ca -in web01.csr -out web01.cert`
  * Enter the passphrase and enter y for both questions.
* Trim the Cert: `openssl x509 -in web01.cert -out web01.cert`
### SCP the Cert from CA01 to Web01
* Use the commands above
### Obtain CA public key
* cd to /etc/pki/CA/
* `openssl x509 -in cacert.pem -out /home/sjohnson/cacert.pub`
### SCP Public Key to Web01
* Use commands above.
### Configure SSL for web
* Install mod_ssl
* Create new secure directory: `mkdir /etc/httpd/ssl`
* Copy public key: `sudo cp cacert.pub web01.cert web01.key /etc/httpd/ssl/`
* Secure folder:
  * `sudo chown -R root:apache /etc/httpd/ssl`
  * `sudo chmod 640 /etc/httpd/ssl/*`
  * `sudo ls -l /etc/httpd/ssl/`
* Modify `/etc/httpd/conf.d/ssl.conf` to reference these new files. 
  * Uncomment "SSLCertificateChainFile"
* Configure SELinux: `sudo restorecon -R /etc/httpd
* restart httpd

### Trust CA on MGMT01
* Under the Manage computer certificates utility, import the cacert.pub into the Trusted root certs folder. 
### Hostname Mismatch
* Edit `C:\Windows\System32\drivers\etc\hosts`
  * Add: `172.16.50.5    web01-sjohnson`

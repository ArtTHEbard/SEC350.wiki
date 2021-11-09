## Pre-Req
### Domain Controller
* ON MGMT01, open the Server Manager and create a Domain Controller
  * Under install roles and features, Install both the Active Directory Domain Services and the DNS Server options. 
  * Once the install is complete, select the option to make this server the DC.
    * Set the root domain name to sec350.local
    * Keep defaults
* Set up DNS for the environment under sec350.local
* Create a named admin account and a regular account.
* Add WKS01 to the domain. 

## AppLocker
### AD
* Create a new OU called Applocker
* Move the Regular user and WKS01 into this OU
### Group Policy
* Create a new GPO called AppLocker
* Go to Computer Config -> Policies -> Windows Settings -> Security Settings -> Application Control Policies -> AppLocker
* Under Executables, right click and select Default Rules. 
* To Create a new rule
  * Right click, select Create New. 
  * Select Deny
  * Leave users as Everyone
  * Select Publisher
  * Select Putty for the Reference File. 
  * Set IE as the Exception. 
* Under the AppLocker main page, select Configure Rule Enforcement. 
  * Select Executable Rules. 
* Right Click on the new GPO and select Enforced. 
### Services
* IN the Service menu, find and start the Application Identity service. 
  * Make sure this service is running on both WKS and MGMT

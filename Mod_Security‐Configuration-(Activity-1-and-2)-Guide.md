<br>
<h1 align="center">Setting Up Mod_Security</h1>
<h3 align="center">Pre-Lab stuff</h3>
1- Launch Apache-base VM 

2- Create an index.html file in /var/www/html if one does not already exist (simply doing server# echo "Hello World" >/var/www/html/index.html will suffice) 

3- Disable the Apache "Testing 123" sample page
    * use cmd mv ( mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/welcome.txt for example)
<br>
<h3 align="center">1. Download & Installation</h3>

1- yum install mod_security -y

2- Check and confirm the integration of the module into Apache:

    * cd /etc/httpd/conf.d/mod_security.conf

    * httpd -M | grep security

4- Now restart the Apache and verify whether the Mod_security module is loaded on restart in the Apache logs: 

    * systemctl restart httpd 

    * tail /etc/httpd/logs/error_log 

6- cd

7- Inspect  /etc/httpd/conf.d/mod_security.conf and look for
```
# ModSecurity Core Rules Set configuration
  IncludeOptional modsecurity.d/*.conf
  IncludeOptional modsecurity.d/activated_rules/*.conf
```
8- Core Ruleset Configuration

    * yum -y install mod_security_crs 

9- Core Ruleset Modification 
    * cd /etc/httpd/modsecurity.d/activated_rules and do the following:

    * vi modsecurity_crs_21_protocol_anomalies.conf

    * Find the rule to "Check that the host header is not an IP address"

    * Place a "#" before the line that starts

     ```
     # SecRule REQUEST_HEADERS:Host "^[\d.:+$" "phase:2,rev:'2',:ver...
     ```

    * Save the file to disable that rule

    * Restart Apache web server


<h1 align="center">Common Attack Type Protection</h1>
<h3 align="center">XSS Attack:-</h3>

* Open a browser and request a "simulated" bad page from your server with the <script> tag at the end of URL. Such as:
```
http://192.168.1.20/??<script>XSS_Attack</script>
```
* Monitor the modsec_audit.log in the /var/log/httpd folder
```
cd /var/log/httpd    
vi modsec_audit.log
```

<h3 align="center">Directory Traversal Attack:-</h3>

* Open a browser and attempt a simulated directory traversal using a URL like the one below.
```
http://server-ip/?../../boot
```
* Monitor the modsec_audit.log in the /var/log/httpd folder

<h3 align="center">Telnet Web Client:-</h3>

```
yum install telnet telnet-server -y
```
* telnet <ip address of VM> 80

<h1 align="center">Apache Mod_Evasive Lab</h1>
<h3 align="center">Pre-Lab Setup</h3>


     


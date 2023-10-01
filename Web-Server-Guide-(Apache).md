<br>
<h1 align="center">Setting Up A Simple Web Server</h1>
<h3 align="center">I: Installing a Simple CentOS Web Server</h3> 
1. Install CentOs ISO

2. Open VMWare Workstation

3. Create New Virtual Machine (Typical)

4. Point to the downloaded ISO 

5. Name it SimpleWeb_your_initials

6. Disk Size: 30 GB as a single file

7. Uncheck "Automatically power on this VM after creation"

8. Customize Hardware: Set Network Adapter to Bridged 
   * (replicate physical connection unchecked) ##This means the VM network adapter should be on the same LAN segment as the host machine. ##

9. Press Finish to complete VM setup

10. Power on VM > Install CentOS and follow prompts

   * Under Installation Summary: 

      * Click on Software Selection, and make sure Minimal Install  is selected

      * Click on Installation Destination, make sure the drive is highlighted + checked - click Done, then Begin Installation. 

11. Set Root password & don't forget it 
<br>
 
<h3 align="center">II: Set-up Apache/HTTPD</h3>

1. Run dhclient to request ip address (may take a moment)

2. Type "ip addr" to see if you have an IP - write down IP for later. "ping -c1 google.com" for good measure.

3. Install Apache/httpd with: yum install -y httpd   (may take a moment)

4. You need to allow http through the firewall: firewall-cmd --permanent --add-port=80/tcp

5. Reload firewall config: firewall-cmd --reload

6. Verify that firewall is open: firewall-cmd --query-port=80/tcp (should report "yes")

7. Start the httpd service: systemctl start httpd

8. Check the current Apache status: systemctl status httpd
<br>

<h3 align="center">III: Creating an HTML web page</h3>

1. Go to /var/www/html as root (default root directory of the web server)

2. Use vi to create a file called index.html (vi index.html) and :wq (save)

3. Restart HTTP by typing systemctl restart httpd

4. Create an HTML doc:
```
   <html>
   <head>
   <title>
      Title goes here
   </title>
   </head>
   <body>
      stuff goes here
   </body>
   </html>
```
* Tips:

   * vi reminder (vi the_filename) will open the file in insert mode:

   * ESC will take you out of Insert Mode

   * Pressing the "i" key will put you back in Insert Mode

   * When all changes are done: ESC (to exit Insert Mode) then ":" will put you in Command Mode then "wq" to write-quit (save) the file.
<br>

<h3 align="center">IV: HTML Links and URL-Class Lab</h3>
Starting with the root directory for your web server: /var/www/html

1. Create the following directories:
```
./about

./locations

./locations/Montreal

./locations/Detroit

./locations/Berlin

.locations/Burlington

./specials
```

2. Add a few relative/absolute links 
   * Relative Path = 
      ```
      index.html
      /graphics/image.png
      /help/articles/how-do-i-set-up-a-webpage.html
     ```
   * Absolute Path=
      ```
      http://mysite.com
      http://mysite.com/graphics/image.png
      http://mysite.com/help/articles/how-do-i-set-up-a-webpage.html
     ```
3. To see folder structure: 
   * yum install tree

   * tree /var/www/html
<br>

<h3 align="center">V: HTTPD-Change Port</h3>

1. Set up Apache to listen on port 8008: 
```
/etc/httpd/conf/httpd.conf
```

2. firewall-cmd --permanent --add-port=8008/tcp

3. firewall-cmd --reload

4. firewall-cmd --query-port=8008/tcp

5. systemctl restart httpd

<br>
<br>
<br>
<h1 align="center">Setting Up Certificate Authority Server</h1>
<h3 align="center">I: Cert Authority Lab Prep</h3>

 _**Description:**_ Configuring a Certificate Authority for the company Joyce101.com so that it can host a HTTPS website)

1. Use Bridged networking

2. Make sure you have an IP Address

3. Create a user account that you can use with SCP (Secure Copy) to copy files to the server.

3a. As root user:
   * useradd username
   * passwd username password_for_account
   * usermod -aG wheel User-Name-Here

4. Make sure SSHD is running (we will need it to scp files)

5. Update firewall to always allow port 22 (SSH/SCP)
   * firewall-cmd --permanent --add-port=22/tcp
   * firewall-cmd --reload
   * firewall-cmd --query-port=22/tcp
<br>

<h3 align="center">II: Creating the Certificate Authority</h3>

On the CentOS server you configured -

1. File system prep

   * cd /etc/pki/CA (change directory)
   * touch index.txt   (CA uses to keep track of certs)
   * echo 1000 > serial  (used to assign serial #’s to certs)

2. Create your CA's private key - use the filenames as indicated

   * openssl genrsa -des3 -out private/cakey.pem 2048
 
3. Create your CA certificate

   * openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem
   * Fill out the prompts + record your entries
   * Make sure to use Joyce101  as organization name, org unit name, and common name when prompted
<br>
<h3 align="center">III: Create the certificate request on your web server</h3>
1. Generate a private key for the web server and a certificate request file

   * openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr

   * Make sure your entries here match those from above
   
   * Do not need the 'extra' attributes

   * Make sure to record the password you set for the private key 

2. SCP the csr file to the Certificate Authority
   *
<br>
<h3 align="center">IV: Sign the certificate on the Certificate Authority>/h3>

On the Certificate Authority Server:

   1. openssl ca -out websrv.crt -infiles websrv.csr

      * Good measure, do a ls -l and cat the new .crt file for due diligence
      
      * Using SCP, transfer the websrv.crt file back to the web server. 

Cat Outputs:
```
cacert.pem
websrv.key
websrv.crt 
```
<br>
<br>
<br>
<h1 align="center">Configuring Apache for HTTPS</h1>
<br>
<p align="center">

 _**Description:**_ Use the certificate file (websrv.crt) you created to set up HTTPS on your web server

</p>
<h3 align="center">I: Setting up Certificate and Key on web server</h3>

On your CentOS Web Server - make sure to copy the files into the following locations:

   1. Web Server certificate: /etc/pki/tls/certs

   2. Web server private key: /etc/pki/tls/private

   3. Install mod-ssl for Apache
      * yum -y install mod_ssl

   4. Update /etc/httpd/conf.d/ssl.conf
      * Find SSLCertificateFile and make sure the path and filename match your certificate file

      * Find SSLCertificateKeyFile and make sure the path and filename match your key file

      * Save file

5. Update firewall to allow port 443 - reload firewall
      * firewall-cmd --permanent --add-port=8008/tcp

      * firewall-cmd --reload

      * firewall-cmd --query-port=8008/tcp

6. Restart httpd
      * systemctl start httpd

7. Browse to your server using HTTPS

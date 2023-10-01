<br>
<h1 align="center">Setting Up A Simple Web Server</h1>
<h3 align="center">Installing a Simple CentOS Web Server:</h3> 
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
 
<h3 align="center">Set-up Apache/HTTPD</h3>

1. Run dhclient to request ip address (may take a moment)

2. Type "ip addr" to see if you have an IP - write down IP for later. "ping -c1 google.com" for good measure.

3. Install Apache/httpd with: yum install -y httpd   (may take a moment)

4. You need to allow http through the firewall: firewall-cmd --permanent --add-port=80/tcp

5. Reload firewall config: firewall-cmd --reload

6. Verify that firewall is open: firewall-cmd --query-port=80/tcp (should report "yes")

7. Start the httpd service: systemctl start httpd

8. Check the current Apache status: systemctl status httpd
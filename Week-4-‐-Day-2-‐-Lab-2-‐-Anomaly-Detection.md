# Task 1

Access xampp using the shortcut located on your Desktop, and start the FileZilla service.

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%201.png)

# Task 2

Double-click the pfsense shortcut on the desktop and log in using the following credentials:
* Username: admin
* Password: pfsense

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%202.png)

# Task 3

Navigate to Firewall > NAT > Port Forward and click the Add button, which is represented by an upward-facing arrow to create a new rule. Configure the following settings for the new rule:
* Destination port range: From port: Other - 21, To port: Other - 21
* Redirect target IP: Single host - [IPv4 of the Windows machine]
* Redirect target port: 21

Finally, click Save and Apply Changes.

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%203.png)

# Task 4

Navigate to Services > Suricata, and select Interfaces.

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%204.png)

# Task 5

Click on the pencil icon next to the existing interface and select WAN Rules. Under Available Rule Categories, select custom.riles and pas the following rule in the Defined Custom Rules text box, then click Save.
```
alert tcp any any -> any [20,21] (msg:"SURICATA TCP port 21 but not FTP"; flow:to_server; app-layer-protocol:!ftp; sid:2271009; rev:1;)
```

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%205.png)

# Task 6

Using pfSense's navigation bar, go to Status > Services and restart the Suricata service.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%206.png)

# Task 7

Open CMD on the Desktop and connect to the pfSense on port 21 using telnet.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%207.png)

# Task 8

From within the FTP connection, execute help a few times to generate network traffic.

![Task 8](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%208.png)

# Task 9

Check for any Suricata alerts by navigating to Services > Suricata > Alerts in pfSense's web interface.

![Task 9](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Anomaly%20Detection/Task%209.png)
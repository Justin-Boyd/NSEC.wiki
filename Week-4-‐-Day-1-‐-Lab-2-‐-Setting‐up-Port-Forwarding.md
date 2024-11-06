# Task 1

Access xampp using the shortcut located on your Desktop, and start the Apache service.

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Setting-up%20Port%20Forwarding/Task%201.png)

# Task 2

Double-click the Chrome shortcut on the Desktop and access Xampp's Apache service via port 8080. Navigate to the website and verify the Xampp version.

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Setting-up%20Port%20Forwarding/Task%202.png)

# Task 3

Double-click the pfsense shortcut on the desktop and log in using the following credentials:
* Username: admin
* Password: pfsense

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Setting-up%20Port%20Forwarding/Task%203.png)

# Task 4

Navigate to Firewall > NAT > Port Forward and click the Add button, which is represented by an upward-facing arrow to create a new rule. Configure the following settings for the new rule:
* Destination port range: From port: Other - 8080, To port: Other - 8080
* Redirect target IP: Single host - [IPv4 of the Windows machine]
* Redirect target port: 8080

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Setting-up%20Port%20Forwarding/Task%204.png)

# Task 5

Navigate to Firewall > Rules > WAN. The port-forwarding rule was automatically added since the Filter rule association is configured.

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Setting-up%20Port%20Forwarding/Task%205.png)

# Task 6

Double-click the chrome shortcut on the Desktop and access the Apache service via the pfSense IP address using port 8080 and the HTTP protocol.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Setting-up%20Port%20Forwarding/Task%206.png)

# Task 7

From the pfSense web application, navigate to Firewall > NAT. Click on the pencil icon next to the existing port forwarding rule to edit its settings, and set the destination port range to 10000.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Setting-up%20Port%20Forwarding/Task%207.png)

# Task 8

Double-click the chrome shortcut on the Desktop and access the Apache service via the pfSense IP address using port 10000 and the HTTP protocol.

![Task 8](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Setting-up%20Port%20Forwarding/Task%208.png)
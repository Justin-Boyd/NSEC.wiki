# Task 1

Navigate to the Windows Client machine, and connect to the VPN using the shortcut on the Desktop.

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%201.png)

# Task 2

From the Windows Client machine, ping 192.168.10.1.

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%202.png)

# Task 3

Move back to the Windows Server machine and double-click the pfSense link on the Desktop. Log in to pfSense using the following credentials:
* Username: admin
* Password: pfsense

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%203.png)

# Task 4

On the pfSense web interface, go to Firewall > Rules. Select the L2TP VPN tab and click Add to add a new rule.

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%204.png)

# Task 5

Change the following parameters to block the ICMP protocol:
* Action: Block
* Protocol: ICMP

Leave the rest of the fields with their default settings. Click Save at the bottom of the page, and Apply Changes. Verify the creation of the rule, which should now be visible in the main window.

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%205.png)

# Task 6

Navigate back to the Windows client and try to ping 192.168.10.1.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%206.png)

# Task 7

Navigate back to the Windows Server and access the pfsense web interface. Create an additional rule with the following parameters:
* Action: Pass
* Interface: L2TP VPN
* Address Family: IPv4
* Protocol: ICMP

Leave the rest of the fields with their default settings. Drag the new rule above the block rule. Click Save and Apply Changes.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%207.png)

# Task 8

Navigate back to the Windows client and try to ping 192.168.10.1 again.

![Task 8](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%208.png)

# Task 9

Navigate back to the Windows Server and access the pfsense web interface. Use the drag & drop to change the order of the rules. Place the block rule above the allow rule. Click Save and Apply Changes.

![Task 9](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%209.png)

# Task 10

Navigate back to the Windows client and try to ping 192.168.10.1 again.

![Task 10](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/pfSense%20Rules%20Configuration/Task%2010.png)
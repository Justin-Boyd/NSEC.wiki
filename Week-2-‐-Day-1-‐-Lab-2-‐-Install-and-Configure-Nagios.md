# Task 1

Access Nagios XI using the shortcut located on your desktop, and then click Access Nagios XI to proceed to the Nagios XI Installation page.

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Install%20and%20Configure%20Nagios/Task%201.png)

# Task 2

On the Nagios XI Installatio page, keep the default settings in the General System Settings section, and choose the Free license type. Click Next, and change the admin password to Aa123456! in the Admin Account Settings section.

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Install%20and%20Configure%20Nagios/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Install%20and%20Configure%20Nagios/Task%2022.png)

# Task 3

Log in to Nagios XI with the credentials you configured in the previous step, and accept the license agreement.

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Install%20and%20Configure%20Nagios/Task%203.png)

# Task 4

Click the dropdown menu at the top, and click Configure. On the left menu, under Configuration Tools, select Configuration Wizards and access the Windows SNMP wizard.

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Install%20and%20Configure%20Nagios/Task%204.png)

# Task 5

Insert the following data into the Configuration Wizard:
1. IP Address: 10.0.65.252
2. Operating System: Windows Server 2019
3. SNMP Community: SNMPcommunityPASS

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Install%20and%20Configure%20Nagios/Task%205.png)

# Task 6

On Step 2 of the Configuration Wizard, scroll down and locate both the Services and Processes tabs. Enter the following Windows services and processes, and tick the checkboxes to the left.

Services:
* Windows Defender Firewall
* Windows Defender Antivirus Service
* SNMP Service

Processes:
* explorer.exe
* OneDrive.exe
* snmp.exe

Finally, click Next.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Install%20and%20Configure%20Nagios/Task%206.png)

# Task 7

Under Monitoring Settings, set the interval for monitoring host services to 1 minute. Finish the installation.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Install%20and%20Configure%20Nagios/Task%207.png)

# Task 8

According to the newly configured monitors - which process was not found?

<details><summary>Answer</summary>
  <pre>
  OneDrive.exe
  </pre>
</details>


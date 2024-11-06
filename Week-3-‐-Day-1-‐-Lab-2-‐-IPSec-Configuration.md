# Task 1

On the Windows Server machine, open the Server Manager and access the Add Roles and Features Wizard.

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%201.png)

# Task 2

Under Server Roles, select Remote Access and add both the DirectAccess and VPN (RAS) and Routing role services in the Role Services section.

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%202.png)

# Task 3

In the Confirmation tab, select the destination server automatically if required and click Yes in the pop-up window. Then click Install. Wait for the installation to end, and click Close.

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%203.png)

# Task 4

On the Windows Server machine, open the Server Manager and click on Tools. Select Routing and Remote Access, right click the server name and click Configure and Enable Routing and Remote Access.

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%204.png)

# Task 5

In the setup wizard, create a custom configuration enabling both VPN access and NAT on the server. Then start the service.

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%205.png)

# Task 6

In the server's properties screen, under the Security tab, configure IPSec to use custom policies with the following pre-shared key: secret.key.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%206.png)

# Task 7

Configure a static IPv4 address pool with the following range: 10.10.10.1 - 10.10.10.100.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%207.png)

# Task 8

Right-click NAT and click on New Interface. Configure Ethernet 3 as a NAT Interface.

![Task 8](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%208.png)

# Task 9

Configure a VPN Gateway on the Ethernet 3 interface with the following private address: 127.0.0.1.

![Task 9](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%209.png)

# Task 10

Create a new Inbound Rule in Windows Firewall and select the appropriate predefined rule to allow the Routing and Remote Access connection.

![Task 10](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%2010.png)

# Task 11

Allow the Administrator user to dial-in the connection, identify the machine's IP address, and reboot the system right after.

![Task 11](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%2011.png)

# Task 12

Switch to the Windows Client machine and add a new VPN connection. For the connection, use the following values:
* VPN Provider: Windows (built-in)
* Connection Name: VPN-LAB2
* Server name or address: [The IPv4 address found in the previous task]
* VPN tyoe: L2TP/IPsec with pre-shared key
* Pre-shared key: secret.key
* Type of sign-in info: Username and Password
* Username: Administrator
* Password: Pa$$w0rd123

![Task 12](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%2012.png)

# Task 13

Change the VPN-LAB2 adapter settings to allow the MS-CHAP V2 protocol, and disable default gateway usage on remote networks. Finally, click Connect.

![Task 13](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%2013.png)

# Task 14

Open the CMD and verify the IPv4 address of the new adapter.

![Task 14](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/IPSec%20Configuration/Task%2014.png)
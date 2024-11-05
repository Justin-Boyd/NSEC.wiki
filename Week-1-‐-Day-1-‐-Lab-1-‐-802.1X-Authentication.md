# Task 1

Verify the connectivity between PC1 and R1.

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%201.png)

# Task 2

Click the AAA server, Navigate to the "Services" tab, and enable the AAA service.

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%202.png)

# Task 3

While in the AAA server's configuration scree, click Add to create a client device account for S1 and S2, as follows:

For S1:
* Client Name: S1
* Client IP: 10.1.0.25
* Server Type: RADIUS
* Key: c!sc0

For S2:
* Client Name: S2
* Client IP: 10.2.0.25
* Server Type: RADIUS
* Key: c!sc0

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%203.png)

# Task 4

In the AAA Server, add four user accounts with the following credentials:
* Username: josh, Password: 1111
* Username: ryan, Password: 2222
* Username: emma, Password: 3333
* Username: dave, Password: 4444

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%204.png)

# Task 5

In S1 and S2, enable AAA using new-model, and set the RADIUS server's IP address and key to 10.3.0.150 and c!sc0 respectively.

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%205.png)

# Task 6

In S1 and S2, configure AAA authentication for dot1x, using RADIUS authentication methods.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%206.png)

# Task 7

In S1 and S2, enable 802.1x authentication.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%207.png)

# Task 8

In S1 and S2, set interfaces FastEthernet 0/1 and FastEthernet 0/2 to use access mode and enable "802.1X" (with default parameters).

![Task 8](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%208.png)

# Task 9

In S1 and S2, save the configuration, reload, and wait for them to finish booting up.

![Task 9](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%209.png)

# Task 10

Click the AAA server, navigate to the "Services" tab, and enable the RADIUS-EAP service. Then, verify the implemented configurations by testing the connectivity between PC1 and R1.

![Task 10](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%2010.png)

![Task 10-2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%20102.png)

# Task 11

In PC1, PC2, PC3, and PC4, enable "802.1x" security, and for each one set a different username and password created in task 4.

![Task 11](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%2011.png)

# Task 12

After providing credentials for the PC to authenticate on the AAA server, test the connectivity between PC1 and R1 again.

![Task 12](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/802.1X%20Authentication/Task%2012.png)
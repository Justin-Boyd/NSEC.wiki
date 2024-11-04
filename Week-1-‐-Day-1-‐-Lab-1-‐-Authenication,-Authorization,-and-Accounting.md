# Task 1

Create a local user localadmin with the password letmein on S1, S2, S3, and R1.

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%201.png)

# Task 2

In the CLI of S1, S2, S3, and R1, encrypt all plain text password on the devices, set the component's domain name to Cyberpro.com, and execute crypto key generate rsa to enable SSH(1024 key length).

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%202.png)

# Task 3

Click the AAA server, navigate to the services tab, and enable the AAA service.

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%203.png)

# Task 4

Within the AAA server configuration screen, click the Add button in the Network Configuration section to create a client device account for S1, S2, S3, and R1, using the following parameters:

For S1:
* Client Name: S1
* Client IP: 10.1.0.25
* Server Types: Radius
* Key: c!sc0

For S2:
* Client Name: S2
* Client IP: 10.2.0.25
* Server Types: Radius
* Key: c!sc0

For S3:
* Client Name: S3
* Client IP: 10.3.0.25
* Server Types: Radius
* Key: c!sc0

For R1:
* Client Name: R1
* Client IP: 10.3.0.1
* Server Types: TACACS+
* Key: c!sc0

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%204.png)

# Task 5

On the AAA serer, add four user accounts with the following credentials:
* Username: josh, Password: 1111
* Username: ryan, Password: 2222
* Username: emma, Password: 3333
* Username: dave, Password: 4444

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%205.png)

# Task 6

On S1, S2, and S3, enable AAA using the new-model command, and set the Radius server's IP address and key to 10.3.0.150 and c!sc0, respectively.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%206.png)

# Task 7

On S1, S2, and S3, configure AAA authentication for login and privileged EXEC, using both RADIUS and local authentication methods.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%207.png)

# Task 8

On R1, enable AAA using the new-model command, and set the TACACS+ server's IP address and key to 10.3.0.150 and c!sc0, respectively.

![Task 8](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%208.png)

# Task 9

On R1, configure AAA authentication for login and privileged EXEC, using both TACACS+ and local authentication methods.

![Task 9](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%209.png)

# Task 10

For each of the devices (S1, S2, S3, and R1), save the configuration and reboot the device.

![Task 10](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%2010.png)

# Task 11

From PC2, open an SSH session to S3 using Ryan's credentials.

![Task 11](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Authenication%2C%20Authorization%2C%20and%20Accounting/Task%2011.png)
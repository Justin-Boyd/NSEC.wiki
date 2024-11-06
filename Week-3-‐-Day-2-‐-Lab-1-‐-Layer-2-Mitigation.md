# Task 1

Access the Global Configuration mode of each switch and set the names of the following VLANs:
* VLAN 10 - Management
* VLAN 20 - Sales
* VLAN 30 - HR

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%201.png)

# Task 2

Access the Global Configuration mode in each switch and apply the following settings:
* FastEthernet 0/1 should be assigned to vlan 10
* FastEthernet 0/2 should be assigned to vlan 20
* FastEthernet 0/3 should be assigned to vlan 30

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%202.png)

# Task 3

Configure GigabitEthernet 0/1 on S1 as a trunk, and verify GigabitEthernet 0/1's administrative mode on S2.

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%203.png)

# Task 4

Set FastEthernet 0/1-3 on S1 and S2 to access mode, disable trunking negotiation, and verify the configuration.

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%204.png)

# Task 5

Create VLAN 100 on both swtiches and name it native. Configure vlan 100 as the native VLAN for GigabitEtherent 0/1 interface on both switches, and verify the trunk configuration.

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%205.png)

# Task 6

Access the Global Configuration mode and apply the following settings on FastEthernet 0/1-3 of both S1 and S2:
* Enable port security.
* Set the violation mode to "restrict".
* Set the authorized MAC addresses to "sticky".
* Configure VLAN 100 as the native VLAN.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%206.png)

# Task 7

Send a ping from each PC to another device on the same VLAN to populate both switches. Then, verify that all port security settings were configured as intended on both switches.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%207.png)

# Task 8

Disable all the remaining unused ports of both switches.

![Task 8](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%208.png)

# Task 9

Disable the Cisco Discovery Protocol (CDP) on all FastEthernet ports.

![Task 9](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Layer%202%20Mitigation/Task%209.png)
# Task 1

In R1, while in configuration mode, enable SNMPv2 and configure the community string as follows:
* Read-Only(ro): p@nd@
* Read-Write(rw): ko@l@

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/SNMP%20Configuration%20on%20Cisco/Task%201.png)

# Task 2

While connected to the R1's terminal, show the updated running configuration for the community string.

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/SNMP%20Configuration%20on%20Cisco/Task%202.png)

# Task 3

Configure the SNMP Manager on the Admin PC.
1. In the Admin PC, locate and click the MIB Browser icon on the desktop.
2. At the top left corner of the MIB Browser window, click on Advanced and provide the following information:
* Address: 192.168.10.1
* Port: 161
* Read Community: p@nd@
* Write Community: ko@l@
* SNMP Version: SNMP version 2
3. Modify R1's hostname to "R1GW" from the Admin PC using the MIB Browser's MIB Tree feature.
4. The hostname configuration can be found at MIB > router_std MIBs > .iso > .org > .dod > .internet > .mgmt > .mib-2 > .system.

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/SNMP%20Configuration%20on%20Cisco/Task%203.png)

![Task 3-2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/SNMP%20Configuration%20on%20Cisco/Task%2032.png)

# Task 4

In R1, confirm that the hostname is configured as R1GW.

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/SNMP%20Configuration%20on%20Cisco/Task%204.png)
# Task 1

Use zeek together with the -C and -r flags to split the provided infected.pcap file into separate ".log" files. Verify that the files were created successfully using ls.

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Zeek%20It/Task%201.png)

# Task 2

Combine the cat and zeek-cut commands to extract the MAC addresses, IP addresses, and hostnames from the "dhcp.log" file.

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Zeek%20It/Task%202.png)

# Task 3

Combine cat, zeek-cut, and sort to display all protocols detected during network inspection with Zeek, by filtering the service column in the conn.log file. Then, combine sort with the -u flag to avoid duplicate lines.

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Zeek%20It/Task%203.png)

# Task 4

Use zeek-cut to inspect the smb_files.log file for the action that was taken, by mentioning the action parameter.

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Zeek%20It/Task%204.png)

# Task 5

Combine the cat and zeek-cut commands to extract the path and share_type parameters from the smb_mapping.log file. Use the -M flag to include all format header blocks in the output, in minimal view. Note that all entries refer to inter-process communication share($IPC) or System Volume directory (sysvol).

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Zeek%20It/Task%205.png)

# Task 6

Combine the awk and zeek-cut commands to extract the source, analyzers, mime_type, and filename parameters from the files.log file to identify entries indicating which files were inspected by Zeek during the network inspection. Then, combine sort with the -u oflag to avoid duplicate lines.

![Task 6](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Zeek%20It/Task%206.png)

# Task 7

Combine the cat, zeek-cut, grep, and awk commands to extract the timestamp of when the Word file was downloaded according to the http.log file. Use the ls and resp_filenames column names. Use the -d flag with zeek-cut to display the timestamp in human-readable format.

![Task 7](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Zeek%20It/Task%207.png)

# Task 8

Combine the cat, zeek-cut, sort, and tail commands to extract the top ten longest connection durations from the con.log file. Use the duration parameter to extract the duration column. The result must be sorted in ascending order.

![Task 8](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Zeek%20It/Task%208.png)
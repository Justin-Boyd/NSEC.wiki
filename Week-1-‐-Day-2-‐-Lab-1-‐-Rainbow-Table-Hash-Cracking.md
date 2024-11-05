# Task 1

Install RainbowCrack to proceed with the investigation of the data breach. To install RainbowCrack, execute the following command using administrative rights (sudo privileges): sudo apt install rainbowcrack

![Task 1](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Rainbow%20Table%20Hash%20Cracking/Task%201.png)

# Task 2

Create a six-number rainbow table of MD5 hashes using the rtgen command with the following instructions:
* Character Set: numeric
* Password length: minimum 1, maximum 6
* Reduction function: 0
* Chain length: 1000
* Number of chains: 4000
* Number of files: 0

![Task 2](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Rainbow%20Table%20Hash%20Cracking/Task%202.png)

# Task 3

Sort the generated rainbow table to optimize its performance for hash cracking using the rtsort . command.

![Task 3](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Rainbow%20Table%20Hash%20Cracking/Task%203.png)

# Task 4

Display the contents of the md5.hash file, which is located within the student's home directory.

![Task 4](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Rainbow%20Table%20Hash%20Cracking/Task%204.png)

# Task 5

Use the rainbow table attack to crack the md5.hash file located in the student's home directory using the rcrack command.

![Task 5](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Labs/Rainbow%20Table%20Hash%20Cracking/Task%205.png)
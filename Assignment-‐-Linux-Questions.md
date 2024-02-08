# **Linux Questions**

### **List five common Linux directories and briefly state their purpose.**

- /bin (Binary): A binary directory contains vital executables (system binaries) that are required for a system to boot, repair, and recover in case of failure. These binaries are necessary for any system to function. 

- /etc (Etcetera): A /etc directory stores system-wide config files and directories. This includes various config files for software and services installed on the system.

- /home: /home directory serves as a “home base” for user directories. A user on the system typically will have a subdirectory here where they can store their personal files and configs.

- /var (Variable): /var directory contains variable data that can change during the system’s operation. This includes spool directories used for print and mail, log files, and various temp files. This is where data that needs to persist between reboots are stored.

- /usr (Unix System Resources): /usr is a repository for system-related files while not required for booting, they typically will include user binaries, documentation, libraries, and sometimes user data. /usr is often shared among multiple machines on a network. 

### **Which command would you use to change directories to /etc/sysconfig/network-scripts/?  Provide a screenshot of the command and a listing of the contents of that directory.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/1e8f1c6e-2e3d-4a97-93d1-6c76182f0ea3)

"cd /etc/sysconfig/network-scripts" to access the directory and "ls" to show the contents of the directory

### **Figure out how to create a directory called "assignment" within your /home/yourname/sys255 directory.  What command would you use to copy the /etc/hosts file to your new directory?  Provide a screenshot of the tree command executed from your home directory.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/d166e553-8208-45f1-9e77-46f6c9fc0b23)

This shows a command of how I made a directory called "assignments"

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/66d1b137-0cae-4144-b050-7f15b63501a7)

This is the tree command executed in my home directory

### **What are the two major text editors used in Linux?  Provide a screenshot of ~/sys255/assignment/hosts in each of these editors (two screenshots)**

The two major text editors are VIM and Nano

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/149f0739-bca6-4650-bfe5-0c12110d002b)

Command I used to access VIM: vi /sys255/assignment/hosts

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/bc94f5bd-cb98-44eb-8847-d00a12c89c2d)

Command I used to access Nano: nano /sys255/assignment/hosts

### **Which file contains a list of user accounts in Linux?  Use the cat command to provide a screenshot of the contents of this file.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/9696f065-76d8-4724-912f-9939ff8ef5c2)

Elevate to root using "sudo -i" and then go into the /etc directory by using the command "cd /etc" and then typing "cat passwd" will show the list of user accounts within Linux. 

### **Which command would you use to create a user account named champlain and set its password.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/be7be9e1-1b62-47e3-b6ae-78879f0bba9d)

While having elevated root access, to add a new user, type “cd /” to access the base directory, next type “useradd champlain” to add the champlain user. Next, type “cd home” to access the home directory, and to see what accounts are in the ls directory type “ls”. Next to add a password to the Champlain account, type “passwd champlain” then type a password in twice to confirm it, and then the account is made. 

### **Which command is used to search for words or files as a pipe ("|") after a command (example: command : ______ search).  Provide a screenshot where you search the concatenated (cat) output of the file from #5 for your username.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/b4d44070-800a-441a-8347-ef2c504c70c9)

This screenshot shows me accessing my etc directory, which I then type "cat passwd | grep /" which shows me the concatenated output of the file of passwords. 

### **In your own words, please list out the process for setting a static IP address on CentOS Linux  (you did this in the lab and it is documented in the video and the wiki links)  Provide a link to your tech journal article. (2 points)**

- Type nmtui
- Then press edit connection
- Next, change the IPv4 to manual
- Then set the IPv4 address, gateway, and DNS server to the right addresses and then set the domain in the search domains
- Next, set the hostname
- Then, restart the OS
- After, confirm everything that was applied by using the commands "ifconfig" and "IP addr". 

### **What is a shell in Linux?**

A shell is a program that allows you to input commands into an OS to perform.

### **What is the difference between su and sudo -i?**

The difference between su and sudo -i is that su means to switch users while sudo -i allows you to run commands as an elevated user.

### **You know parts of the command you want to use to accomplish something, yet need to know more about the command and what options there are first. Where can you look in Linux to find additional information about a specific command?.  Provide a screenshot where you find more information about the "tree" command.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/e9e08786-aa67-4b1e-8e3a-09d64331c935)

After typing the command "man tree" it brought me to the manual for the tree command.

### **What command would you use (be specific) to find out who is logged into the computer right now?  Provide a screenshot.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/58ae3b0f-50d7-45bb-b37a-a691553404e9)

The "who" command is used to find out who is logged into my computer

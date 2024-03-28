# **Bash Scripting lab**

## **Lab Setup**

### **Configuration setup**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/b06904c9-1497-4d7a-a1b5-f3d0869e7884)

Before I start the lab, I put in to show that I am logged into my admin account and that I am on my wks02-kerry VM. After I ssh into my web01-kerry server I elevate to root and then confirm the version of Bash and where the SH's file path is which is in /bin/bash.
> This is done so I can determine who I am logged into and where I am logged into before running the lab, and to confirm the bash version and where bash resides within web01. 

### **Path Environment Variable + All Environment Variables**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/b69b8587-3610-4b5b-99f8-73b3d33162b1)

This image shows the command **_"echo $PATH"_** which is the Path Environment variable. This tells your Bash Interpreter which directories to scan for applications that match your desired command. Additionally, typing env will list all the Environment variables that you have.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/067839b9-3f4c-4afa-bbb7-70941b772e98)

This image shows the same command **_"echo $PATH"_** but instead of in root, it's in the normal user. The difference between the root version and the normal user is that instances of anything containing **_root_** are removed. The string **_"/root/bin"_** is removed from the end of the output and **_"/home/kerry/.local/bin:/home/kerry/bin"_** replaces it. 

### **Seeing Hidden Files + Shortcuts**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/ff2c67a3-9dcd-40ee-b9e0-91dccab34974)

In this screenshot, I first utilized the command **_"ls -la"_** which makes a list of hidden BASH files. This includes a range from see the command history with **_".bash_history"_** to see the BASH config file with **_".config"_**. Below that, I show various commands where I enter certain file locations such as Firewalld, and print the working directory of it by using the command **_"pwd"_**. I do this as well with the home directory, which prints out **_"/home/kerry"_**. 

### **"Simple" Bash Script**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/6acbeece-435f-42e9-975f-75f71db63e31)

This image shows a simple bash script that you could make. All the script tells is that this is a Bash script. You can tell as the first line is **_"#!bin/bash"_**. Next it echos **_"Welcome to SYS255"_** and **_"Kernel Version"_** which will display when you run Bash on the file. The command **_"uname -a"_** which displays all the system information including the operating name, version, date and time of creation, etc. Then it does **_"echo Linux Version"_** which shows what version of linux is running. This is possible as it locates the redhat release with **_"cat /etc/redhat-release"_**. Then it runs **_"echo "Currently Logged In Users"_** and after that runs the command **_"w"_** which may not seem crucial but this provides information about the users who are currently logged into the VM. 

After running the program, this should be your output:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/41ec7a97-d63d-4745-adfe-6a6ff0b98b61)

### **Changing Permission of a Script File**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/e71672c4-3cb2-4ad6-805e-1c96bb7f5beb)

This image shows me performing the command **_"chmod 744"_** to a file called **_TestScript.sh_**. This pretty much gives the owner and group of a file or directory all permissions, and every other use will have read permissions instead. To show this in a better way, you can do **_(4 + 2 + 1 = 7)_** which in this case (4) gives the ability to read, (2) gives write, and (1) executes permissions to both the user and group, and only read (4) permissions to others. 

### **A Parsing Script**

In this part of the lab, I will be working with the **_"/etc/group"_** and **_"/etc/passwd"_** files. Below is a screenshot of doing a simple **_ls -l_** of the file which lists what's inside of it. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/92142f45-ecab-4abe-a0c0-fa4c98bcf805)

This next image shows me performing the command **_"awk -F '[:]' '{ print "group:" $1, "grouped:" $3 " members:" $4 }' /etc/group"_**. This one-line command parses the /etc/group file and plucks out the first, third, and fourth fields as shown using **_awk_**.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/25f4d79f-09f9-4d3f-8cca-14a26d129433)

This then puts us to the next section of the lab which is pipelining with |.

### **Pipelining with |**






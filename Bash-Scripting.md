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

This image shows a simple bash script that you could make. All the script tells is that this is a Bash script. You can tell as the first line is **_"#!bin/bash"_**. Next it echos **_"Welcome to SYS255"_** and **_"Kernel Version"_** which will display when you run Bash on the file. The command **_"uname -a"_**

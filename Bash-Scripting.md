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

## **Deliverables**

### **Deliverable 1.  Provide a screenshot of filtering entries with the group "wheel".**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/f9a3050d-1160-474e-b3ab-4522bf96e393)

In this screenshot, I filter the results of the users to those who are in the group "wheel" by doing the command **_"awk -F '[:]' '{ print "group:" $1, " groupid:" $3 "members:" $4 }' /etc/group | grep wheel"_**. 
> This command also filters those results to sudo users as well.

### **Deliverable 2.  Provide the screenshot running a one liner and its output that you used to produce the similar output above.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/a71d5361-0263-40bf-a81a-4201ae8aaf84)

Using the command **_"awk -F '[:]' '{ print "name:" $1, " uid:" $3, " group_id:" $4, " homedir:" $6, " shell:" $7 }' /etc/passwd"_** we can create a similar script to the one that parsed **_/etc/group_**. This lists the names, the UIDs, GIDs, Directories, and Shell Fields of everything within that file. 

### **Brace Expansion + Installing Tree**

**What is Tree?**

Tree is a cross-platform command line program used to list or display the content of a directory in a format that looks like a tree. This is beneficial as it shows the directory paths and files in each sub-directory and a summary of the total number of sub-directories and files. 
> **_SOURCE: https://www.tecmint.com/linux-tree-command-examples/_**

**How to Install Tree**

All you need to do is type in **_"sudo yum install tree"_** and it installs it. 
> No need to restart it or anything, it works right off the rip. 

**Brace Expansions**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/8ffc6d36-8f13-41f1-b2f4-fdf5880c24b7)

In this screenshot, I created the directory **_"bashstuff"_**, I then created 9 directories by doing the command **_"mkdir -p bashstuff/{dira,dirb,dirc}/sub1/sub2"_** and then displayed that by doing the command **_"tree bashstuff/_**. 

**Loops**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/0ba72542-7b51-4435-a491-9766484e0bf3)

In this screenshot, I create a sequence from 1 through 10. The next part then tells the script to echo **_"num:"_** onto the existing numbers to make it a proper list. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/cd104de0-f6b9-443e-9005-a0948fb04935)

I then recreated this sequence into a script called **_"loop.sh"_**. When I run the script through bash, it outputs the same thing that I created above. 

### Deliverable 3.  Ping Sweeper.  Convert the script above, using both the echo and possibly the ping command on the following line (1 ping only).  Attempt to ping 192.168.4.1-10. Provide a screenshot showing your updated bash script **_syntax_**, and its output. It should have an **_output_** similar to that shown below.  For a challenge, filter out the **_failed_** pings.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/66838f19-28f9-46e9-9d65-329725cde300)

This is the script where it says if the destination IP is reachable or not and below is the output of said script:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/3a165a16-00ab-4a10-a768-dcc9710960ce)

Here is an altered version of this script where the failed pings are filtered out and not shown:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/813dade9-cfb4-4ec2-893d-eeb69873c82f)

Here's the output:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/26f48b90-0a95-494b-b5f8-f9b70fb9ed8e)

This straight-up removes the fields of where the unreachable IPs would be located but leaves it with a harsh gap in the list. The better alternative would just be to remove the mentions of an unreachable IP in the script altogether as shown below:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/647c3844-ae9c-4709-ae0d-b5343a9021fd)

Here is the output:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/16116e6d-d13a-4937-96af-4b4618cd1bcc)

### **Deliverable 4.  Create an nslookup script (nslu.sh) that provides just the DNS names for those systems found.  Use your Virtual LAN address space this time 10.0.5.x.  Provide a screenshot showing your updated bash script syntax, and your output.**

**What the script looks like:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/cc78ad88-fbdf-4b47-9fd3-45e6de77baf5)

**What the output looks like:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/f58fb1ee-fb26-4a0c-98ed-75129ed8fa6c)

### **Basic Input Parameters**

Below is the syntax for a script called **_"params.sh"_**. The screenshot shows what happens when you run the script in root inside the /etc/passwd sub-directory:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/cb18ad0d-fcba-4921-a4e0-5b1817726cb6)

### **Deliverable 5.  Modify one of your previous scripts to take an input parameter (perhaps a network prefix).  Provide a screenshot of both the output and the shell script syntax.**

**This is the syntax for the modified nslu.sh script that I created:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/d9589d2c-feb8-4faa-9f3a-91191c43e0e1)

**The output of this modified script is below:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/57b193a9-28e5-45e9-a999-b29bdaf21eec)

### **Deliverable 6: Install nmap and create a bash script that will ask for user input on nmap parameters (hint: look up command switches for nmap parameters), and then execute those parameters after nmap is installed.  Run an nmap quick scan against your 10.0.5.0/24 network.  Provide a screenshot of your script output, as well as the script syntax.**

### **Installing Nmap**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/8f49a98e-3d6b-4e94-9d04-cfd3bd8935da)

All you have to do is use the command **_"sudo yum install nmap"_**

This is a script I made for the nmap scan:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/59a431e2-2c8d-44a1-b83e-4f6a5390cacf)

Running nmap with the script:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/2a932e25-22d7-4438-9318-3695595f48bf)
> **Not a complete screenshot for privacy reasons**















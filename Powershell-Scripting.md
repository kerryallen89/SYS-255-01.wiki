# **Powershell Scripting**

## **Lab Setup**

### **Prerequisites**

First, make sure you're using your AD Server, File Server (FS01), and your wks02 server. Also, you have to be logged into the user "alice" for this assignment as shown below.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/209437b9-8a87-413f-af46-05c2f0d19a98)

### **Path, shortcuts, command completion, and history**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/c9251ee2-10d1-4c57-9cb9-19218b830326)

This screenshot shows me performing commands within PowerShell such as **_"Write-Host $env:Path"_** and various other commands such as viewing what is inside the users file and the history of commands within alice.

### **Looping**

This code sequence shows the assignments of the $env:Path string to the $mypath variable. This is then followed by the conversion of that path to an array using a split operator. Once there is an array displayed, you can loop through it using the Foreach method. Which allows you to describe a language command that can traverse all the items in a collection of items. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/8e902220-e5e2-4f62-baf8-4637e5cb8ac6)

### **Aliasign and Get-ChildItem**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/2b45af94-0880-42c3-a2ee-4b72877f9329)

This screenshot shows the object-oriented nature of Powershell. The legacy  **_dir_** and **_ls_** commands point to a Powershell **_"cmdlet"_** called **_"Get-ChildItem"_** If the object contains other objects, it can be enumerated. 

### **Create your own Alias**

Here I created an Alias of another command that is commonly used in Linux systems which is **_"ifconfig"_**. This replaces the command **_"ipconfig"_**.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/bcd4378e-837d-45bf-86fc-ad8fb3103a4c)

Next, I am going to create a new Alias for another command which includes the command **_"tracert"_** and **_"traceroute"_**. I did this the same way I made ipconfig into ifconfig.

### **Deliverable 1.  Create and demonstrate your own alias other than ifconfig.  Provide a screenshot of the alias creation syntax and execution.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/dbb7a9e9-e491-4f90-8c0c-866db53c648d)

### **Creating a script**

After typing in the command **_"mkdir scripting ; cd scripting ; notepad servers.txt"_**, it opened up a notepad for a file called **_"servers.txt"_**. I also created a file for a script that responds using the txt file called **_"servers.ps1"_**. Below are the contents of both files and the commands I used to create both of them. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/d2f19712-63fa-4550-96ab-94d91f86c096)
> The ps1 file is used later in this part of the lab, it's better to create it now just to have it in advance. I had trouble trying to do that part as the ps1 file didn't exist when I needed it. Also, look at what file you are in when doing these commands, The amount of times I had to check to see I wasn't in **_"C:\users\alice\scripting\scripting\scripting"_** was so bad. 

This screenshot shows Powershell getting the content of server.txt:

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/422ad6f8-6e13-4abd-a97b-4dd617a96c45)

This shows me accessing the contents of **_"servers.ps1"_** and utilizing the Set-Execution-Context command. This allows current users to run local scripts and digitally signed remote scripts. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/e399c1a6-37e0-4edc-8bdf-48cf1f6ec080)

### **Deliverable 2. Extend this script to ping each server in the list one time. Provide a screenshot showing the syntax and output of your script.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/b5cabae9-d194-4580-b161-e80f940d859e)

This screenshot shows the scripting working by pinging the list of websites inside of **_servers.txt_**. Beside the Powershell terminal is a screenshot of the script itself. I added the line **_"ping -n 1 $server"_**. 

### **Parameters**

The script, as created, has a flaw in that the path and file name of the servers.txt file are "hard-coded", as opposed to being dynamically passed in as a parameter.  Take a look at the following program, and then extend servers.ps1 to accept a file path as a parameter.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/44991073-e1f0-4584-ad15-7fe31ad566a5)

**Consider the following set of DNS Resolution Commands:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/54605feb-df60-4b8e-b108-ddc16d3f630b)

### **Deliverable 3.  Write a script that takes two parameters that include the DNS response Type and a file with a list of hosts. Your output should look similar to the following.  You may need to conduct some research to see how to pass more than one parameter.  Provide a screenshot of your syntax and execution output.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/9d35f5ab-8147-4886-9965-3c680d945d8a)
> $listofthings and $type are the parameters being passed in the script.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/4bad136e-2a78-4df9-b472-d1c5da686585)

### **Remote Powershell**

Move over to your AD Server (Windows Server) and open up a Powershell prompt.  Though Windows does not natively support SSH for remote access, Powershell can be invoked remotely using PSSession.  Refer to the following screenshot.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/669a62f1-cf50-4964-bac8-58ae20a91622)

**My attempt at this:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/48fcaf1b-54d1-4ba3-9b5b-0b24e8282b28)

### **Deliverable 4.  Provide a screenshot that shows a remote PS-Session and the command of your choice on FS01.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/e832f2da-2991-46d2-81de-62ee72f1fcb3)

### **Deliverable 5.  The following command shows how one can just launch a command remotely without having an interactive session.  Explore the -ScriptBlock Option and provide a screenshot showing your own command launched on FS01.**

**_EXAMPLE_**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/25aca552-7814-4d3a-b210-dd6363eeda51)

**_My attempt at this:_**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/54af7f63-862a-4ba4-8489-7bbfe22a7a82)

### **Deliverable 6. Using Powershell on AD, figure out how to add a single user to Active Directory, and then how to add that user to a domain group that you create.  Provide a screenshot that shows the command syntax and execution w/ response.**
> You need to run Powershell as Administrator for this step

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/165a5178-d363-44b8-b35a-b469aab5b9b6)

`New-ADUser -SamAccountName "TotallyNotKerry" -Name "Not Kerry"`

> **Arguments for this command:**
>
> `-SamAccountName`
>
>* Specifies the User Logon Name
>
> `-Name`
>
>* Specifies the full name of the user 
>
> SOURCE: https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser?view=windowsserver2022-ps

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/e15609d4-2f8a-43ca-879c-15c6d136581a)

`New-ADGroup -Name "CoolGroup"`

> **Arguments for this command**
>
> `-Name`
> * Specifies the CN (common name) of the group
>
> `-GroupScope`
>
> * Specifies the scope of the group
>
> SOURCE: https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adgroup?view=windowsserver2022-ps

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/85fb03dc-fdc4-43d7-a905-66a4667a6aa0)

`Add-ADGroupMember -Identity "CoolGroup" -Members "TotallyNotKerry"`

> **Arguments for this command:**
>
>`-Identity`
>
> * Specifies the group to which you want to add members to
>
> `-Members`
> 
>* Specifies the users (or groups if desired) you want to add to the group. If you want to add multiple members, you can do that by separating them with commas in the command line. 
> 
> SOURCE: https://learn.microsoft.com/en-us/powershell/module/activedirectory/add-adgroupmember?view=windowsserver2022-ps

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/65f1b8d6-df70-487d-b6aa-c660e6fabaa9)

`Get-ADGroupMember -Identity "CoolGroup"`

This command is a way to verify the group membership of the user. Included in the screenshot is that **_Not Kerry_** is in the group.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/c3ba4b6a-cde3-4af5-ab47-613f599428da)

`Remove-ADUser -Identity "TotallyNotKerry" -Confirm:$false`

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/deef293a-752a-4f74-9f34-5923e85d601e)

`Remove-ADGroup -Identity "CoolGroup" -Confirm:$false`

**FINAL SCREENSHOT FOR DELIVERABLE 6**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/6cf22f04-7cdf-4cb3-b935-cf1b88c5fa2f)

> I did this just so I could submit what I did entirely into my submission document

### **Deliverable 7:  If you try the PS-Remoting commands against your workstation, it may fail due to firewall and other issues.  Research the problem and see if you can resolve them.  Take a screenshot of remote command invocation from AD to your workstation.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/49ed0998-6fc7-4175-89e3-0946408bf34d)

* To enable remote Powershell capabilities on wks02-kerry, I first had to run the command `Enable-PSRemoting -Force` in **_Powershell Administrator_** on wks02-kerry. 
> I originally thought you had to run on ad02-kerry, but it took me 15 minutes of searching on StackOverflow and Reddit to figure out it should be enabled on where you want to remote to. 

I did run into a problem trying to connect to the remote session between WKS02-KERRY and AD02-KERRY. Despite enabling the WinRM firewall exception, it still doesn't work. I tried using and not using administrative PowerShell. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/8bc98801-1d5c-48a9-ad9f-800f188dc169)

screenshot of it not working via hostname and below will be a screenshot of it not working via IP address

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/e64be081-3bf1-4381-9c46-70412aa6b022)

> Im gonna see if disabling the firewalls on both AD02-KERRY and WKS02-KERRY will work and to check the connectivity of both.

I found out that my ad02-kerry DNS manager had my WKS02-kerry IP addressed logged as **_"10.0.5.100"_** and not **_"10.0.5.150"_**. I fixed it and I eventually was able to ping my wks02-kerry from ad02-kerry.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/f9b61490-8b55-43da-9f7d-b28a5bb036aa)

After fixing that and trying to connect to my FS01-KERRY again to see what went wrong, this finally happened.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/be5d126e-3f4a-4403-b18a-f172feedb70f)

**I WAS ABLE TO GET IT TO WORK!!!!!**





















# **Securing SSH Lab Walkthrough**

### **STEP 1**

I ssh-ed into my DHCP02-kerry through Powershell on my WKS02-kerry VM. After doing this, I elevated my access from my default user to my root user by performing **_sudo -i_**. After being elevated into root access, I then performed the command **_"nano /etc/ssh/sshd_config"_.**
> Doing this opens up the main SSH configuration file which allows you to modify what happens when you ssh into the desired workstation.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/59d0f229-6e6f-4131-a53b-ce9a5f793148)

### **STEP 2**

After performing this command and opening up the configuration file, you are prompted with a list of prompts that could be modified. The prompt we want to modify is **_"PermitRootLogin yes"_**. We want to make the "yes" a "no" which will prevent you from performing a root login.

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/b9442afa-e4e1-4662-a6d4-8465639ee5f2)

> For the action to take effect we must also remove the _"#"_ from the prompt as well. If we don't, then this prompt will act as a comment within the file. **MAKE SURE TO WRITE OUT THE FILE AS IT WON'T SAVE!**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/611109a2-78ac-468b-92e7-0bbcd4a731c3)

### **STEP 3**

Next, we must restart the SSH daemon service by performing the command **_"systemctl restart sshd"_**. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/d46a715b-0367-43cf-8773-47e4f40c46ae)

> If we do not perform this command, the ssh services will not be updated and the changes we put in will not work.

### **STEP 4**

Finally, when I try to log in as a root user into my DHCP server, I will get a **_"Permission Denied"_** error. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/35d6db4f-1f85-43dc-97d5-b617af5b1aeb)

To now log into root, you **MUST** first log in into your normal account, in this case, it's **_"kerry"_** for me. This is used for extra security and to limit who can access your account in the first place as they now must know the name of your user. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/22874905-24e4-4bac-bcf3-33953fc9b752)

> If this change is something you do not like after you're done with the lab, all you have to do is go back into the ssh config file and change the **_"no"_** to **_"yes"_** on the **_"PermitRootLogin"_** option and then restart the sshd service.

### **DELIVERABLES**

**Deliverable 1.  Once you are convinced that root can no longer login, provide a screenshot that shows how this failure was captured in the logs:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/133194b8-1e2e-46ba-984f-10f77cce21dc)

This screenshot shows my attempt at ssh-ing into my DHCP server with root access once. Putting the command **_“cat /var/log/secure | grep “not met”_** inside will display the logs of trying to SSH using a root login. This shows my attempt to login once with root access and it says that it wasn’t met. 

**Deliverable 2.  Figure out how to determine what root’s uid (user id) is.  What is it and based on the logs, what logic is used to prevent root's login?**

I presume the root's user ID is below the number **_"1000"_** as it is displayed with **_"requirement "uid >="_**. An account with a user ID of 1000 or above is a non-administrative (non-rooted) account. THE first created root user account would have a user ID of below 1000. This parameter of having a required UID of 1000 or greater prevents an immediate login with a root account, which also increases the system's security. 




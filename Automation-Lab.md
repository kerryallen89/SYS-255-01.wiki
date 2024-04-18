# **Automation Lab**

### **Deliverable 1. Perform multiple routine testing for connectivity and name resolution via 1-liners similar to the below screen:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/f8ef0d63-7152-4c83-8d2e-4301cfd12cec)

This screenshot above shows the three command prompts on clone01-kerry, clone02-kerry, and clone03-kerry. The command was `whoami; hostname; hostname -i; nslookup ad02-kerry | grep -i name; ping -c1 ad02-kerry | grep "packets transmitted"`

### **Deliverable 2.  ssh into either clone2 or clone3 using your ssh key.  The passphrase you enter is only for unlocking your local private key on clone1, as opposed to logging into the remote system itself.  Provide a screenshot that shows the prompt for your passphrase as well as the login into clone2 or 3 that does not ask for a password.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/f25e0ab5-dad3-4b33-9ae4-9aa3dffd2efa)

The screenshot above shows me ssh-ing into **_kerry@clone02-kerry_** from **_root@clone1-kerry_**. But instead of asking for the password for kerry@clone02-kerry, it asks for the passphrase for the key I created which is located in **_'/root/.ssh/id_rsa'.
> Beforehand, I had done this on **_"root@clone01-kerry"_** so it might show in the logs along side kerry@clone01-kerry. But I went back to do it on a non-root user as I may have thought I messed up a future step do to it. 

### **Deliverable 3.  Provide a screenshot showing passwordless login to clone2 or 3 after having loaded the ssh-agent and private key.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/552d3c01-fe3e-45fa-afd4-411312ac1559)

The screenshot above shows the commands I put in to extend the time of the ssh session and to ssh into the other two clone VMs. Originally, trying to extend the time of the ssh session would not work. It would output that it **_Could not open a connection to your authentication agent_**. I came to a solution that by typing in the command `exec ssh-agent bash` found on stackoverflow. I believe this command allows for you to access the ssh-agent, as whoever came up with the solution didn't show an explanation. **_(CREDIT: https://stackoverflow.com/a/20403535)_** After entering that command, everything worked and I was able to extend the time of the ssh session, and was able to log in without passwords for only **_kerry@clone02-kerry_** as shown below. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/34aaf025-d0e4-4c72-932d-b275e3a6e3f7)

I went back to see why I wasn't able to log into **_kerry@clone03-kerry_** without a password and I saw that I only added the private key to my clone02-kerry VM. So I added the key to kerry@clone03-kerry and this was the output. 

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/ef697250-1d58-4fa5-87fa-52a88d1f8793)


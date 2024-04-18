# **Automation Lab**

### **Deliverable 1. Perform multiple routine testing for connectivity and name resolution via 1-liners similar to the below screen:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/f8ef0d63-7152-4c83-8d2e-4301cfd12cec)

This screenshot above shows the three command prompts on clone01-kerry, clone02-kerry, and clone03-kerry. The command was `whoami; hostname; hostname -i; nslookup ad02-kerry | grep -i name; ping -c1 ad02-kerry | grep "packets transmitted"`

### **Deliverable 2.  ssh into either clone2 or clone3 using your ssh key.  The passphrase you enter is only for unlocking your local private key on clone1, as opposed to logging into the remote system itself.  Provide a screenshot that shows the prompt for your passphrase as well as the login into clone2 or 3 that does not ask for a password.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/f25e0ab5-dad3-4b33-9ae4-9aa3dffd2efa)

The screenshot above shows me ssh-ing into **_kerry@clone02-kerry_** from **_root@clone1-kerry_**. But instead of asking for the password for kerry@clone02-kerry, it asks for the passphrase for the key I created which is located in **_'/root/.ssh/id_rsa'.
> Beforehand, I had done this on **_"root@clone01-kerry"_** so it might show in the logs along side kerry@clone01-kerry. But I went back to do it on a non-root user as I may have thought I messed up a future step do to it. 
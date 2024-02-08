# **Lab 03 | Linux**

## **Deliverables:**

### **Deliverable 1.  Login as the named user (not root!) and attempt to ping google.com, ad01 and fw01.  Provide a screenshot similar to the one below that shows the three successful pings.**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/acf03d81-f441-48e4-950c-bb033ce2fc6d)

This screenshot shows successful pings of Google.com, my active directory (ad01-kerry), and my firewall (fw01-kerry) after successfully creating A hosts and PTR records on ad01-kerry and configuring my network settings. 

### **Deliverable 2.  Using WKS01, Provide a screenshot showing the successful ping using dhcp01's hostname only (leave off yourname.local).**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/c47c2deb-6bce-4e37-a1bd-ea9f101ac11b)

This screenshot shows a successful ping from the command prompt of my DHCP server on wks01-kerry. 

### **Deliverable 3.  Provide a screenshot that shows a successful SSH session as your named Linux user from wks01:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/daa1c696-5b36-43df-b31d-68354b18b37e)

This screenshot shows a successful SSH session through Powershell into my dhcp01-kerry server through my wks01-kerry server. 

### **Deliverable 4:  Provide the first 10 commands recorded in your history file:**

![image](https://github.com/kerryallen89/SYS-255-01/assets/113961774/c3d38673-259a-4f27-bcf6-5f7d71342ee3)

While SSH-ed into my dhcp01-kerry under the sys255 directory, these were the first 10 commands I performed while inside the directory. I showed this while using the command "history | head -n 10". 

### Deliverable 5.  This is a two-part question:

### - What security implications does this file represent?  List at least one pro and one con.

The pro of this file is it shows you a list of the commands used that changed something inside your DHCP server. The con of having this file is other people can see what you have done, and it also isn’t secured either.

### - What command is used to clear bash history?

The commands I used to clear bash history were “history -c” to clear the history and “history - w” to write the clear, which confirms it. 

### **Lab 01 | Environment Setup**

### **Deliverable 1: Screenshot showing a successful ping from fw01 to champlain.edu:  Select 8 to get a shell, and then execute the ping shown below.  Type exit to leave the command shell.(3 points)**

![image](https://github.com/kerryallen89/SYS-255-01-System-Admin-Net-Services-I/assets/113961774/8d3b6c33-b70c-464c-8b25-b1e1087a4c34)

**This screenshot shows the successful ping from FW01 to Champlain.edu with one successful ICMP packet because the top highlighted message shows that 64 bytes were returned. The bottom highlighted message shows 1 packet being transmitted and 1 being received, as well as 0.0% packet loss.
**

### **Deliverable 2: On wks01, figure out how to invoke powershell and provide a screenshot similar to the one below showing the output of the following commands:  whoami, hostname, ping -n 1 google.com and ipconfig (2 points)**

![image](https://github.com/kerryallen89/SYS-255-01-System-Admin-Net-Services-I/assets/113961774/763a35f0-d599-46d0-b087-51a16e637893)

In this screenshot, it shows me using Windows PowerShell. I use the command whoami to figure out what the name of the workstation I am using, I also then use the command hostname to figure out the name of the host (obviously the name of the host). In the second part of the screenshot, I ping google.com using the command ping -n 1 google.com which sends 32 bytes of data allowing for 1 packet to be sent and received with 0 packets lost. After that, I use the command ipconfig /all the Windows IP Configuration and the details of the Ethernet Adapter. These details include the hostname, the IP address, the default gateway, the DNS server, the subnet mask, and the MAC address. 

### **Deliverable 3: Take a screenshot showing successful navigation from wks01 to champlain.edu using chrome.  Make sure to get the Virtual Machine Name banner (2 points)**

![image](https://github.com/kerryallen89/SYS-255-01-System-Admin-Net-Services-I/assets/113961774/7a0652cd-bc44-459c-8ff4-3ee4ff48c734)

This screenshot shows the successful navigation to Champlain.edu using chrome on the wks01 VM. Included in the screenshot is my Virtual Machine name banner which is wks01-SYS-255-01-kerry.allen. 

### **Deliverable 4: On wks01, research how to use the tracert command against champlain.edu with a maximum of three hops.  This command should illustrate how packets are being routed from your private LAN to your WAN Provide a screenshot showing your tracert command and hops 1-3. (1 points)**

![image](https://github.com/kerryallen89/SYS-255-01-System-Admin-Net-Services-I/assets/113961774/9495fba8-0efb-4b18-9b3b-0615d70b49c7)

**This screenshot shows the successful tracert against [www.champlain.edu](http://www.champlain.edu/). Normally, the tracert command will do a maximum of 30 hops. But to do a maximum of 3 hops (or any amount of hops) you can do the command tracert -h 3 [www.champlain.edu](http://www.champlain.edu/) -h represents the maximum amount of hops the tracert has to do. I also marked out the tracing route which is to www.champlain.edu  which also shows the site's IP address which is 209.115.107.132. The final box shows the amount of hops that were taken, how long each hop took which was 1 millisecond, and the locations of each hop.**

### **Consider this lab.  What technical terms or steps were you unfamiliar with?  Provide at least 3 examples (1 point).**

**A step of the lab I was unfamiliar with was manually inputting the IP address, Subnet Mask, Default Gateway, and Preferred DNS Server into Windows. Almost all of the time, Windows automatically connects to the network and you’re all good. However, for this assignment, I had trouble trying to access the TCP/IPv4 Properties and trying to get connected to the network. I have done this before with a packet tracer where you need to manually put in the network configurations, but for Windows, this was new for me. In the TCP/IPv4 Properties, I saw Preferred DNS Server which I know, but I am curious about what Alternate DNS Server is. Is it some sort of backup for the Preferred DNS server, or is it a completely different DNS server altogether?**

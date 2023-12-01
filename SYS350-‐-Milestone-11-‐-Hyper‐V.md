# Thomsen Tech Journal

# Lab Doc : [Here](https://github.com/dthomsen116/SYS-350/blob/main/Milestone%2011/SYS-350%20Milestone%2011%20-%20Hyper%20V.pdf)

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment

This week we will wipe our original ESXi Host (superX) and install Windows Server 2019 (GUI) in its place.  You can run HyperV on Server Core but you still need another Windows Host to manage it.  We will therefore use the Desktop Experience.  One of the major challenges will be to get the enormous ISO image deployed to our superX server.  A USB thumb drive makes the most sense.

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1. Download and boot the Windows ISO

2. In the Server Manager, install the HyperV feature.

3. Set up the proper networks

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/cf1276ad-63b7-4a43-84ee-73e83f70e2f8)

4. Configure the AD server

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/ec72938d-0309-454f-aced-927f9f781de8)

5. Install WAC and access the hyperv from the browser

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/b7dd31ae-96b7-496a-90af-e6158a9de8ec)

6. Create a PfSense VM and configure the WAN and LAN 

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/b33001d2-6e0c-4e3f-a5f3-8a9bf5c3b832)

7. Create a Win11 VM and configure it and prove connection

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/cac85d92-96bb-415d-a1f1-6d0131433c2f)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

- Configured your Windows 11 Host

> Downloaded the file for HyperV, extracted it then went to create a new virtual machine but selected a different boot option shown below. Everything else is a basic install of a VM

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/42a0fa6c-b4b4-4fa1-9ce8-cdfe0df20c35)

- Installed HyperV and Management Tools (Powershell is great for this)

> This was done through the add roles and features section of the Server manager. Find the Hyper-V box and select it, and let the server reboot. 

- Installed WAC

> This was just a simple download from the link in the lab doc. Then to access it, navigate to __https://super16:443__

- Configured Your HyperV Networks (this is not straight forward)

> This was not too difficult, just tedious. Enable the network connections for the super16 first so that the virtual machines can interface with them. Then, using the class' network assignments, I configured the pfSense firewall for the WAN and LAN. This was able to connect to the machines and with some minor tweaking the firewall and networks were working and running together. 

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/98982059-356b-4e42-a462-2477e129087a)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/7b68f8ad-e0c2-43d5-a9f3-fff3576c872b)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/41cddf50-a1a1-4af2-840d-91ba713dee1d)


- How you created and configured your firewall of choice

> Two interfaces, WAN and LAN. WAN is the HyperV WAN network with specific mapped addresses in the spreadsheet. The LAN was custom to be any range so I used the 10.0.16.0/24 network. I also navigated to the pfSense interface on the win11 box and ran through the setup wizard

## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

I had an issue within my pfsense firewall that had caused a lack of internet connectivity. I had created a domain and when utilizing that domain name in the pfsense firewall, it had disconnected to the internet. 

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
# Thomsen Tech Journal

## Stated Goal of the Assignment

💡In Milestone 2, we are going to attempt to complete all of the typically slow housekeeping procedures such as AD installation, vCenter installation & update, and licensing that are a necessary part of our enterprise. Be prepared to kick off a task, get a cup or two of coffee, walk the dog, do some journaling. Come back to the console every 15 minutes to interact as necessary to complete the long running process you are working on. It is imperative you have this lab complete before the next milestone begins.


## Lab Document

- [Milestone Two Lab Documentation](https://github.com/dthomsen116/SYS-350/blob/main/Week%202/Milestone%202%20-%20AD%2C%20vCenter%2C%20and%20SSO%20Integration%20FA23.pdf)

## References (or links included in the lab documentation)

* [Vsphere installation guide](https://docs.vmware.com/en/VMware-vSphere/7.0/vsphere-vcenter-server-703-installation-guide.pdf)
* [SSH Sysprep Script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) (Thank you Devin)
* [Setting up AD350](https://drive.google.com/file/d/1n6tKHdRvojqcXmJQVPsBWjlNItthxzaS/view?usp=sharing)
* [Vcenter Install and Setup](https://drive.google.com/file/d/1IjURvaxPwUdoBzInhBUXNPHzI1FZfX9q/view?usp=sharing)
* [SSO Integration Video](https://drive.google.com/file/d/1U6K_qh0PrJK0_MNB2AscefFKta5SD6uF/view?usp=sharing)

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

### Step 1: Add Server 19 and VCSA ISOs to DataStore 2

This was relatively straight-forward, with only a few hiccups along the way.

- Enable SSH within the _Host Settings_ and ssh into the ESXI server from mgmt

- Use the wget command to download the ISOs from the local data servers
> `wget http://[SERVER]/[FILENAME]` 

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/109ee111-46a2-494f-9b05-ccfda08942ab)

### Step 2: Set up the Windows Server AD box -- `ad-350-david`

- Set up using sysprep by pressing `ctrl+shift+F3` 

- Open Powershell adjacent to the sysprep window and edit the config using `sconfig`
> Follow Lab Docs for the config and next following steps

- Install SSH and VMWare tools, then power off, change network and CDROM, then take a BASE snapshot

#### Networking
 
```
IP:  10.0.17.4/24
 
GW: 10.0.17.2
 
Initial DNS: 10.0.17.2
 
Hostname: ad350-david
 
Domain Name: david.local 
```

- Create named admin users

- Create A+PTR records for fw, mgmt, ad350 (and vcenter later, just noting it here)

### Step 3: VCenter Installation & Licensing

- Create DNS records for esxi as well as vcenter

- Mount the installer by navigating to the correct directory and running the `./install` command

- Go through installer and reboot

- Update Vcenter and wait for the install (Log into the vcenter admin server (same address at :5480))

- Login using the administrator credentials

- Create Data center and set up licensing

### Step 4: SSO Integration

This was all very simple and was just following the video posted above.



### Physical Hardware

#### N/A


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**



## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

### Its always DNS...

![](https://cdn.discordapp.com/attachments/882322262408179715/1151959673138843648/image.png)

Had issues trying to set up the DNS, was able to ping the IP address, but was unable to access vcenter through the DNS address

![](https://cdn.discordapp.com/attachments/882322262408179715/1151963796487819355/image.png)

### Solution - I had to update the `nameserver` in /etc/resolv.conf as it was pointing at the wrong address. 


### Login Struggles

![unnamed](https://github.com/dthomsen116/SYS-350/assets/71229951/874e6bc4-f1b7-48cb-b924-7bf4c22ad114)

I kept recieving this error when logging into the root account, and was struggling to figure out where I had gone wrong, because everything else was working. 

### Solution - I was using the wrong username and instead of `root` I was meant to use `administrator@vsphere.local`


## Further Questions
**List out any questions that arose while working on the assignment.**

### DNS
The DNS for my super16 address is still not working. Is this an issue on my end or is it something behind the scenes causing this issue?
### Solution
Go to the right [link](https://super16.cyber.local/ui/#/login)🙄 

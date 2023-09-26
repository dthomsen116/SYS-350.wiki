# Thomsen Tech Journal

## Stated Goal of the Assignment

💡This we will be working with virtual templates in the form of an OVA file that we imports as well as templates the we create ourselves.  A Template is a FULL copy of a virtual machine that can stand alone.  It can be customized to receive pre configured parameters

## Additonal Notes:

I found this infographic that was a pretty accurate depiction of the goal of this lab for better visualization:
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/160e21b4-4d9e-48f2-b450-b2ac16ccd6c1)



## Lab Document

- [Milestone Three Lab Documentation](https://github.com/dthomsen116/SYS-350/blob/main/Week%203/SYS-350%20Milestone%203%20-%20Nested%20Virtualization%20and%20Templates.pdf)

## References (or links included in the lab documentation)

* [OVA_FILE](https://download3.vmware.com/software/vmw-tools/nested-esxi/Nested_ESXi7.0u3_Appliance_Template_v1.ova)

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

> ## Part One - Nested Virtualization

>> ### Step 1: DNS Entries on ad350
>> - This was as simple as going into AD-350 and adding A and PTR records
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/8bb1b0fb-75e0-4719-aa42-b2e47256a1ac)

>> ### Step 2: ESXi Auto-Start
>> - This was also very simple, just navigating to the AutoStart settings and enabling the VMs in order. 
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/79b8fa10-8662-4763-941f-888bebdee901)

>> ### Step 3: Three ESXi Virtual Appliances
>> - This was a bit of a process to get working, but I have documented the whole process of creating one nested machine, which was redone twice after. 

>> #### Creating the virtual machine:
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/3c131d5a-0ffd-465f-a5b5-90860cbc9a6e)

---

>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/f36303cd-a0e8-4929-ac2b-3848ad372126)

---

>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/96c90407-497f-4822-8003-21e98b54d447)

---

>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/4847159a-ed9b-448c-a1f9-ad246bc1dc32)

---

>> Steps 4/5 are just reviewing details as well as EULA acceptions
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/028dd707-4b62-40be-a012-909ebfcb02af)

---

>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/911afd68-ba92-4eb7-b1c2-1ca39790cbd8)

---

>> (Before the next step, I had to edit the 350-internal network settings)
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/3877d64f-7073-496e-86c2-352989f2ffe4)

---

>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/f2022545-b164-4ce5-a740-eb8095f5ea5f)

---

>> This is the screen where network, hostname, as well as DNS is configured (so don't mess up).
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/63e61dc4-eeaa-4e1f-9230-6a4c9e83f5a3)

---

>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/650ac996-08dd-4301-aa1d-fd4df6504099)


---

>> The machines then had to be added as a host, which was as simple as selecting the cluster >> add host >> and setting up each one individually.

>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/b8fb4fa6-1c7f-4326-8d30-e6d150fd3813)

>> A NOTE: within the setup for setting up a new host, is the following options which had given me issues when leaving it selected. Other than that small bump, everything went smoothly here 

>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/817a72c5-c27a-436f-973f-2f0c474a49de)

---
 
> ## Part Two - Templates (convert VM to Template- then Clone)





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

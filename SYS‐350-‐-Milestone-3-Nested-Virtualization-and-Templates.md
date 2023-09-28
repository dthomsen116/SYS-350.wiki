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


>> ### Step 1: Configure DHCP on your 350-Internal Network
>> I did this within pfsense and it was as simple as enabling DHCP, then setting the pool for the addresses to be used. 
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/373a3a34-9014-4c02-b78f-ea4d461ff441)

>> ### Step 2: Create an Ubuntu VM
>> This is straightforward and explained in the lab documentations

>> ### Step 3: Conversion of VM to a template
>> This was relatively simple once I was able to figure out the correct inputs to create the templetes.
>> The first step after the creation of the VM is to create a VM Customization Specification. This is the set up for the configuration of VMs created with the template. 
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/529ce211-b6ba-4f0e-a969-ed4ba1fd345e)

>> ### Step 4: Create New VM from Template
>> The next step is to make the actual template of the VM. This is done simply by right clicking the host and selecting Template >> Convert to Template
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/c5150c04-6f80-407c-8d23-00d94aca4532)

>> These steps are relatively simple and require a hostname and basic VM setup.
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/62ebcd00-2f2c-49aa-8816-d48605675d16)
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/d533c83d-88bb-48f8-aa4d-787af9886e19)

>> ## Step 5: Create a Rocky VM -> Template -> Cloned VM
>> This was the same exact process as the last step with a different OS.
>> To check that both of these templates were created properly, I wanted to make sure that they have IP addresses that.
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/e2ba692b-8b94-473a-83f8-38843504dae3)
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/839158a9-14d6-4c10-8173-69509e71f918)
>> ![image](https://github.com/dthomsen116/SYS-350/assets/71229951/373a3a34-9014-4c02-b78f-ea4d461ff441)



### Physical Hardware

N/A


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

N/A

## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

> Other than a few basic hiccups, nothing to report

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
# Thomsen Tech Journal 
## Worked with [Robbie Segee](https://github.com/RobertSegee)

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)


## Stated Goal of the Assignment
Any virtualization product will fail the test if it doesn't support Windows.  In this milestone we will generate a new Windows Server GUI image and then deploy it as an instance on OpenStack


## Steps from the Process
**Document any notes that were taken while working on the assignment.**

Lab Doc: [Here](https://github.com/dthomsen116/SYS-350/blob/main/Milestone%2010/SYS-350%20Milestone%2010%20-%20OpenStack%20and%20Windows.pdf)


### Install KVM based Virtual Machine Manager

**Step one: Install**

```
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager
sudo systemctl is-active libvirtd
```

**Step two: Add goblin user to libvirt group**


`sudo usermod -a -G libvirt goblin`


Then reboot.

**Step three: Check to see the running KVM**


`sudo virt-manager`

![49202641-9967-4007-a462-e90f3bdc61f8](https://github.com/dthomsen116/SYS-350/assets/71229951/a5462b5c-c5ef-4062-bb9d-8da2a6b21915)

### Creating the instance

![0a1944cf-47ee-4c75-856f-7d0cef694fe4](https://github.com/dthomsen116/SYS-350/assets/71229951/84c4446d-ba35-4fd3-8097-88062c4a5b76)

### Setting up the VM

![9c6d7fd1-83bb-4c26-ac38-6aaad4a3c6ee](https://github.com/dthomsen116/SYS-350/assets/71229951/0d35e6a7-d863-4dcc-b2e9-9c6c82a87365)

Changed device and disktype to virtio

![40b459ce-558d-4371-9584-919bb26183e9](https://github.com/dthomsen116/SYS-350/assets/71229951/a9180eb3-58f4-4c85-9b08-2f1da5816057)

Win Server ISO

![69872527-6b14-4c74-9565-7278d6021521](https://github.com/dthomsen116/SYS-350/assets/71229951/7911359a-e7cc-4d61-bbfd-f1fa2b1f4ce4)

VirtIO Drivers ISO

![f24e1507-d07f-4f7e-b102-9e27ba4f757b](https://github.com/dthomsen116/SYS-350/assets/71229951/afdeffe3-7195-40af-bcb7-9bc29dd4b3a7)

Networking

### Setting up virtio drivers

![b95ddb0e-fb4b-4566-a444-f42530ab62d4](https://github.com/dthomsen116/SYS-350/assets/71229951/03d1e5da-3580-4ab9-a9f9-59e8fd7606b9)

![31d3e460-71a2-4784-a8c6-0b7935bf35c0](https://github.com/dthomsen116/SYS-350/assets/71229951/33b4f43f-438c-4867-9f52-276c8221b577)

![e998a9fa-f37f-4da0-87eb-8c9ff93f6517](https://github.com/dthomsen116/SYS-350/assets/71229951/37ad10de-0b7f-4339-a007-ccaeb92f1fb3)

![ea380566-f0df-4e72-84c9-7f76143b3d9a](https://github.com/dthomsen116/SYS-350/assets/71229951/923a3ec4-5e8b-43ad-b464-4139a7ec433b)

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

We were unable to use OpenStack to create the original instance due to an ongoing and unfixed SSH issue. This has been documented in Milestone Nine as well as worked on with the professors. We were able to recreate everything except the OpenStack instance within this milestone. 

## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A

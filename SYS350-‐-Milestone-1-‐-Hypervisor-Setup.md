# Thomsen Tech Journal

## Stated Goal of the Assignment



## Steps from the Process
**Document any notes that were taken while working on the assignment.**

### Lab Docs

- [Milestone 1 - Hypervisor Setup](https://github.com/dthomsen116/SYS-350/blob/main/Week%201/SYS350%20-%20Milestone%201%20-%20Hypervisor%20Setup%20-%20FA23.pdf)

- [mgmt](https://github.com/dthomsen116/SYS-350/blob/main/Week%201/mgmt1.pdf)

- [pfsense](https://github.com/dthomsen116/SYS-350/blob/main/Week%201/pf.pdf)

- [vSwitch](https://github.com/dthomsen116/SYS-350/blob/main/Week%201/vSwitch.pdf)

### Physical Hardware

- Use the physical server to boot ESXI from a USB

- Follow the steps from the lab documentation to configure the device with no major issues. 

- Access the ESXI webpage from the IP used during configuration and follow lab documentation to get the pfsense firewall and Xubuntu mgmt machines up and running.  


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/ff94b2f3-ea8d-4058-b596-2bdc08f35a4a)

### Sure hope it meets this standard!

## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

### VM going AWOL
When connecting to the ESXI from my home computer, I ran into an issue with the pfsense box going rogue. I am unsure what caused this issue, but the solution was relatively simple.

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/68bcb472-8be2-4052-a831-a36f712f9aa8)

#### Solution: Register an existing VM and locate the .vmx file for the already created VM.

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/0bea01ae-68b5-4c4c-875e-60b27ea65494)


### DNS not working properly

I configured the DNS on ESXI and I was unable to connect to the new domain.

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/0d0ab31d-8a29-43db-b087-16702d046c33)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/c7079c4c-1073-4e79-81c5-b1cd2b2ab6b6)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/60d151ca-5c86-4aca-8825-2d7324b5933f)



## Further Questions
**List out any questions that arose while working on the assignment.**




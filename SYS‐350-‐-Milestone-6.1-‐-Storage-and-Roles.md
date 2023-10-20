# Thomsen Tech Journal

## Stated Goal of the Assignment

💣NFS is not natively secure and it is easily abused.  There are options for authentication.  For right now our NFS access is limited to the Joyce network

One thing we do for the NFS shares used in the data center is have a dedicated private LAN where those NFS shares are exposed to the associated storage only interfaces on our hypervisors.  This connection is high speed and the NFS shares are SSD backed.



## References (or links included in the lab documentation)

N/A

## Lab Documents

- [Milestone Six Lab Documentation](https://github.com/dthomsen116/SYS-350/blob/main/Milestone%206/SYS-350%20Milestone%206.1%20-%20Storage%20and%20Roles.pdf)

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

### Creating the NFS Storage
This was relatively straightforward following the lab documentation. Not much of the lab was left to interpretation. Select the host > Storage > New Storage > Config it > Done. 

### Creating Roles
This was a bit more in depth, however, the lab doc goes into detail about each step of the process. The general idea is to create the users and the roles, and apply them to the folders and VMs within VSphere. Editing permissions was a bit tedious but other than that, it followed the steps outlined in the lab docs. 


## Physical Hardware

N/A


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

This lab was very straightforward and the only issue I ran into was poor time-management.

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
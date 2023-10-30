# Thomsen Tech Journal

# Lab Doc: [HERE](https://github.com/dthomsen116/SYS-350/blob/main/Milestone%208/SYS-350%20Milestone%208%20OpenStack%20Deploy.pdf)

## Stated Goal of the Assignment

🔥Rather than wiping and rebuilding our esxi servers, we are going to use spare SuperMicro servers to build an xubuntu based virtualization host.We are using a GUI on xubuntu as many of the single host tools only listen on localhost and it's nice to have a browser available to usesys on the host.

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

### Installing Ubuntu on Bare Metal

This was supposed to be a simple installation of Ubuntu, however our dedicated super seemed to have a drive issue. We were able to get a new super, however missed out on the installation of Ubuntu. 

### Installing OpenStack
This was very straightforward and the commands are within the Lab Document. Very simplified the process is: snap install microstack > run initialize command. 

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/f2622c92-2010-491b-a262-fc3bfa64427e)
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/cf8bc5f7-8ff0-4c64-a5ee-c0cc65abbcee)

### Accessing OpenStack
This was also very straightforward and was simply opening the web page as well as testing it with a test image. We then were able to SSH into the CIRROS box. 

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/8c1ca9ec-7672-400e-8c94-3b0832e9ba9e)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/8c529f6c-9c63-4dd7-bac0-443f71c361f2)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/aaccb070-00ea-42c7-bf97-acb659464a1e)



## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

Bad Install:

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/6a1bccf9-a50a-40d4-8104-72db58aeaf87)

Fix:

Move to a new Super


## Further Questions
**List out any questions that arose while working on the assignment.**

N/A

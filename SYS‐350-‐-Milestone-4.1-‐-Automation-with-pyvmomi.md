# Thomsen Tech Journal

## Stated Goal of the Assignment

💡Any systems administration activity that is characterized by a good deal of pointing and clicking, selection of options, typing of free text such as IP addresses, names of VMs and arbitrary commands is prone to error.  Automation makes systems administration tasks more consistent and easily repeatable.  VSphere has a vast array of automation options including ansible, powercli, the REST API, Terraform and likely others.  We are going to use python3 in conjunction with the pyvmomi library to learn about automation of enterprise virtualization tasks.

You will need to brush off your python skills...



## References (or links included in the lab documentation)

The following pyvmomi samples are great and provide simple driver programs to invoke some common vsphere operations.  You are encouraged to import and use functions from the tools directory in your own programs.

[These samples](https://github.com/vmware/pyvmomi-community-samples) have all the vsphere examples you will need to complete your program.  You will just need to integrate it and modify as you see fit.

[This](https://youtu.be/63nw00JqHo0) is a great tutorial for making a basic python program with a menu.

[Demonstration](https://drive.google.com/file/d/1y3HFHps05un4oQng-kziiyaZph86w4bI/view?usp=sharing) of interactive login using pyvmomi

[Instructor Demonstration (without the code review)](https://drive.google.com/file/d/1sAfPiJW42T8n1d158WVa8RrF2rXD8FgT/view?usp=sharing)

Another awesome [resource](https://vthinkbeyondvm.com/pyvmomi-tutorial-how-to-get-all-the-core-vcenter-server-inventory-objects-and-play-around/)

## Lab Documents

- [Milestone Four Lab Documentation](https://github.com/dthomsen116/SYS-350/blob/main/Milestone%204/SYS-350%20Milestone%204.1%20-%20Automation%20with%20pyvmomi.pdf)

- [pyVmomi Script Walkthrough](https://github.com/dthomsen116/SYS-350/blob/main/Milestone%204/Thomsen_Code_Exp.mp4)

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

To be honest the steps of this lab were very straightforward. We were meant to install the pyvmomi package as well as a few other basic ones such as vim and vscode. After this, it was just a programming challenge to make a working script/function. There were multiple ways to go about this and I decided to use a class method. If you would like to review the code, [GO HERE](https://github.com/dthomsen116/SYS-350/blob/main/Milestone%204/Thomsen_4.1.py).

I could have gone the route of making it similar to a bash script, but having taken Python OOP, a Class system seemed the most optimal for this, as well as allowing easy addition of more functions. 


### Physical Hardware

N/A


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

I burned a lot of time working on the presentation of the script, both on the front and back end. I added many comments along the way so that if this is to be revisited, I am not lost in what is happening within the script. Additionally, I formatted the output so that it was both visually pleasing and easy to read because honestly, that is one of my favorite parts of working with python. It is not perfect yet, however allows for altercation or additions in the future. 

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

The main trouble I ran into was regarding documentation for pyvmomi. Locating the proper queries in order to have the proper output took much more research and trial and error than I feel was necessary. Other than this, and a few sytax/python issues (I am currently taking C++ so it all got jumbled), there was not much trouble to write about. 

## Further Questions
**List out any questions that arose while working on the assignment.**

Will we be adding on to this script in the future?
# Thomsen Tech Journal
## Worked with [Robbie Segee](https://github.com/Robertsegee)

## 3. Services

### Steps:
1. Identify the required services.
2. Explore the different services.

### Commands:
- `microstack.openstack XXX list`
> - catalog 
> - user
> - image
> - network
> - hypervisor


### Screenshots:

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/01a898a8-2e47-42cd-9adb-890b9d9850f4)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/670814e1-4d54-40b1-9a43-9e98bf481834)


## 4. Dashboard

### Steps:
1. Change the theme
2. Change admin user password
3. Navigate project and admin and identity menus

### Commands:
- N/A

### Screenshots:

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/fc72063b-4a07-4185-b428-f0e87f19c0bf)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/343428f7-24d3-4aa0-9329-5ee22c033285)


## 5. Templates

### Steps:
1. Download [Ubuntu 20.04 LTS](https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64-disk-kvm.img)
2. Create a new template image.


### Commands:
- `$ openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu-focal`
- `$ openstack flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`


### Screenshots:

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/a26e54e6-9a7c-4ef6-8d12-b117ee4b6e8d)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/ad88d722-bc32-4697-aad0-4a6577b99af4)


## 6. Identities

### Steps:
1. Manage Roles

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/26690fb0-f9dc-41e9-81c0-1d26fa7ae7ba)


2. Manage Projects

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/c282ad71-3971-4d6d-97fe-041680399cb3)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/11671fda-7fd7-4a26-9609-12bc09498e6e)

3. Manage Users and Groups

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/798c0a5e-5e1a-490a-bf42-6c07fe6b4d6e)



4. Manage Membership and Assignment

```
openstack group add user --group-domain mydomain --user-domain mydomain mygroup myuser
openstack role add --project myproject --project-domain mydomain --group mygroup --group-domain mydomain member
```

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/ca35c815-b10f-4afc-9e92-12a24cc3cceb)

5. Set up Admin User

```
$ openstack role add --project myproject --project-domain mydomain --user admin --user-domain mydomain member
$ openstack role add --project myproject --project-domain mydomain --user admin --user-domain mydomain admin
```


### Commands:
- `$ openstack domain list`
- `$ openstack role list`
- `$ openstack project list`
- `$ openstack user list`
- `$ openstack group list`

### Screenshots:


## 7. Multi-tenancy

### Steps:
1. Enable multi-tenancy features.
2. Configure tenant-specific settings.
3. Manage multi-tenancy functionality.



### Screenshots:

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/c2d42b12-ae85-487a-80e5-8572b62ad91e)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/6fd71896-405d-468b-a7af-a096e2bf7a5a)



## 8. Network

### Steps:
1. Navigate to the network configuration section.
2. Set up networking parameters and rules.
3. Test the network configurations for reliability.

### Screenshots:

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/d04792af-4f7e-4407-b4e4-c65168be22cd)

Create the Network

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/6ebbd242-ab8d-4446-b781-a7b7605d0a69)

Create Subnets

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/0329a339-7d7f-41ca-9ce1-b7ab825aac9a)

Create Router

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/1020ceb1-7f85-4058-9562-71f5a82ba6d2)

Set Gateway

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/24307d1c-38f3-4848-ad4c-06b0c71ce78a)

Floating IP

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/4a065e06-caa4-48ae-b291-7e596828e027)

Security Group

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/bc39859a-d766-478d-8cd9-5852230fbcf1)

Rule Creation

## 9. Instances

### Steps:
We had MAJOR error within this step. We were able to create instances, however we were unable for the life of us able to figure out how to fix this error.

### Issues:

### HTTP 401 Error
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/cc3c3dec-ba9f-4edc-93e3-3a7fb10eefdb)

### Unable to retrieve Instance List as the goblinscout user
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/c9efb55d-35f7-4d8e-b76a-8efadf924846)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/dbb18282-64fa-4dc2-9fc7-42689d799d3f)

### Keypair Troubleshooting
After the premade keys were not working, we had decided to make a keypair using `ssh-keygen` and import it into OpenStack. This also proved to be fruitless. 


## Additional Notes:

Had to install openstack to try and resolve the SSH issues
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/9ff34f3b-a9a3-41d1-9631-33b23029b040)

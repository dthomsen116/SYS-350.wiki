# Tech Journal SYS 350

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
1. Access the identity management system.
2. Create or manage user identities.
3. Assign appropriate roles and permissions.

### Commands:
- `identity command1`
- `identity command2`
- `identity command3`

### Screenshots:


## 7. Multi-tenancy

### Steps:
1. Enable multi-tenancy features.
2. Configure tenant-specific settings.
3. Test and verify multi-tenancy functionality.

### Commands:
- `multi-tenancy command1`
- `multi-tenancy command2`
- `multi-tenancy command3`

### Screenshots:


## 8. Network

### Steps:
1. Navigate to the network configuration section.
2. Set up networking parameters and rules.
3. Test the network configurations for reliability.

### Commands:
- `network command1`
- `network command2`
- `network command3`

### Screenshots:


## 9. Instances

### Steps:
1. Access the instance management interface.
2. Create, modify, or terminate instances as needed.
3. Monitor instance performance and resource usage.

### Commands:
- `instance command1`
- `instance command2`
- `instance command3`

### Screenshots:


# Thomsen Tech Journal

## Stated Goal of the Assignment

The goal of this assignment is to add new networks to the host, configure the pfSense firewall, clone server templates, configure network settings, and establish user roles and permissions.

## Steps from the Process

### 1. Adding New Networks

This was pretty straightforward and can be shown in the screenshots below. Host > Configure > Virtual Switches

<img src="" alt="screenshot" width="200"/>
<img src="" alt="screenshot" width="200"/>
<img src="" alt="screenshot" width="200"/>
<img src="" alt="screenshot" width="200"/>
<img src="" alt="screenshot" width="200"/>
<img src="" alt="screenshot" width="200"/>
<img src="" alt="screenshot" width="200"/>
<img src="" alt="screenshot" width="200"/>
<img src="" alt="screenshot" width="200"/>

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/ce1fdc2d-06c1-4009-aea8-adc815fb0f75)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/1d9a050a-5cbd-4283-b8e9-5020f19b08ba)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/2c0a893a-ad91-4471-92f2-f69835eae82d)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/2e36df50-ef68-40af-a9bf-2b93b5cfeae3)

- Added DMZ and MGMT networks to the host.
- Connected new network adapters to the pfSense firewall.
- Selected appropriate subnet/network addresses and assigned IPs to the pfSense interfaces.

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/12578c95-6752-4722-8b2a-ee5c95977e41)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/6d69d49c-43e8-4038-a0ee-5fad0551f951)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/638aad8f-d2f1-465b-b204-1027c68e013f)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/c7f968f9-c576-44ea-adc7-5c9bbc6575f1)

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/85242a97-4c27-49a4-99ed-083cfba2f894)


### 2. Cloning Rocky Template for Web Servers

- Cloned the Rocky Template to create web01-yourname and web02-yourname servers.
- Placed them on the DMZ network.
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/7325c74b-05f5-4fc1-975d-b5fb0e9eefdb)



- Configured appropriate IP addresses/settings.
- Installed Apache as the web service.
- Created a simple web page on each server with myname and servername.

### 3. Cloning Ubuntu Template for Backup and Monitor Servers

- Cloned the Ubuntu Template to create Backup01-yourname and Monitor01-yourname servers.
- Placed them on the MGMT network.
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/dd559ad5-9a03-4c10-bbc3-222a2be65360)

- Configured appropriate IP addresses/settings.
- Configured Firewall settings.
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/ffbd8a55-a869-48c0-af03-9e5601ad80a8)

- Allowed both DMZ and MGMT to access the Internet.
- Allowed MGMT and LAN to access DMZ, but not vice versa.
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/8c6a56da-1b04-4833-af33-001100f508da)
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/664f5769-714f-472d-a4da-0789a7c1b2d8)
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/6fe5344e-24ad-4865-8d7e-5cd1242f3421)
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/09b9a132-3679-473c-8fa1-dfc65f8ef7b1)
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/4fc04a88-abe1-467f-8bd6-041732ae629c)


### 4. Creating Users and Roles

- In Active Directory, created 2 groups: webdev and sysadmin.
- Added 2 users to each group.

### 5. Configuring vCenter Roles/Permissions

- Configured roles/permissions in vCenter:
  - webdev group can only access web01 and web02.
  - sysadmin group can only access web01, web02, Backup01, and Monitor01.
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/c8063a9c-4ebe-4bb6-8e14-af2cbc7b4fb1)
![image](https://github.com/dthomsen116/SYS-350/assets/71229951/9e26ea34-5281-4aa5-8466-8daea2349e7a)


## Additional Notes

- Network configuration should follow best practices and security guidelines.
- Regularly update and maintain firewall rules and permissions to ensure security.
- Keep documentation up to date for future reference.

## Troubles Encountered

- Encounter some challenges during the firewall configuration, but resolved them through research and trial-and-error.
- Ensured that proper network segmentation was in place to prevent unauthorized access.

## Further Questions

- How can we further enhance the security of DMZ and MGMT networks?
- Are there any additional services or tools that could improve the network environment?
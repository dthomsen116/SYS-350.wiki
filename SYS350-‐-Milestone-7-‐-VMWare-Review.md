# Thomsen Tech Journal

## Stated Goal of the Assignment

The goal of this assignment is to add new networks to the host, configure the pfSense firewall, clone server templates, configure network settings, and establish user roles and permissions.

## Assignment:

![image](https://github.com/dthomsen116/SYS-350/assets/71229951/f7258417-85f4-4a89-b62d-a4f34ba6e1f1)


## Steps from the Process

### 1. Adding New Networks

This was pretty straightforward and can be shown in the screenshots below. Host > Configure > Virtual Switches

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/2e82f251-819a-48ae-9acb-bdce66013f60" alt="screenshot" width="750"/>

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/ce1fdc2d-06c1-4009-aea8-adc815fb0f75" alt="screenshot" width="750"/>

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/1d9a050a-5cbd-4283-b8e9-5020f19b08ba" alt="screenshot" width="750"/>

Then the adapters were added to the pfsense firewall

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/2c0a893a-ad91-4471-92f2-f69835eae82d" alt="screenshot" width="750"/>

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/2e36df50-ef68-40af-a9bf-2b93b5cfeae3" alt="screenshot" width="750"/>

Next the pfsense firewall was adjusted and the adapters finalized

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/12578c95-6752-4722-8b2a-ee5c95977e41" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/6d69d49c-43e8-4038-a0ee-5fad0551f951" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/638aad8f-d2f1-465b-b204-1027c68e013f" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/c7f968f9-c576-44ea-adc7-5c9bbc6575f1" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/85242a97-4c27-49a4-99ed-083cfba2f894" alt="screenshot" width="750"/>


### 2. Cloning Rocky Template for Web Servers

Made one copy of Rocky and assigned it an IP 

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/7325c74b-05f5-4fc1-975d-b5fb0e9eefdb" alt="screenshot" width="750"/>

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/e192ea28-7327-4476-b785-27e237f2e9af" alt="screenshot" width="750"/>

```

NGINX install was very standard. `sudo dnf install nginx` was used and then the index was edited and the service started. After this, I cloned the already running web01-david to make web02-david as an exact duplicate with a different IP and index page. 

```

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/09b9a132-3679-473c-8fa1-dfc65f8ef7b1" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/4fc04a88-abe1-467f-8bd6-041732ae629c" alt="screenshot" width="750"/>


### 3. Cloning Ubuntu Template for Backup and Monitor Servers

- Cloned the Ubuntu Template to create Backup01-yourname and Monitor01-yourname servers.
- Placed them on the MGMT network.
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/dd559ad5-9a03-4c10-bbc3-222a2be65360" alt="screenshot" width="750"/>


Configured appropriate IP addresses/setting as well as Firewall settings.
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/ffbd8a55-a869-48c0-af03-9e5601ad80a8" alt="screenshot" width="750"/>


- Allowed both DMZ and MGMT to access the Internet.
- Allowed MGMT and LAN to access DMZ, but not vice versa.
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/8c6a56da-1b04-4833-af33-001100f508da" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/664f5769-714f-472d-a4da-0789a7c1b2d8" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/6fe5344e-24ad-4865-8d7e-5cd1242f3421" alt="screenshot" width="750"/>





### 4. Creating Users and Roles

- In Active Directory, created 2 groups: webdev and sysadmin.
- Added 2 users to each group.

Groups: webdev and sysadmin
Users: webby1, webby2, sys1, sys2

No Screenshots. This should be self explanatory. 

### 5. Configuring vCenter Roles/Permissions

- Configured roles/permissions in vCenter:
  - webdev group can only access web01 and web02.
  - sysadmin group can only access web01, web02, Backup01, and Monitor01.

<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/3cbac4eb-81c3-469c-991f-aab0b6299417" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/c8063a9c-4ebe-4bb6-8e14-af2cbc7b4fb1" alt="screenshot" width="750"/>
<img src="https://github.com/dthomsen116/SYS-350/assets/71229951/9e26ea34-5281-4aa5-8466-8daea2349e7a" alt="screenshot" width="750"/>



## Additional Notes

N/A

## Troubles Encountered

- ESXI box had stopped connecting to vsphere after editing the pfsense firewall. Just needed a power-cycle and it worked fine. 

## Further Questions

N/A
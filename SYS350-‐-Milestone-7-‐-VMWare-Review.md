# Thomsen Tech Journal

## Stated Goal of the Assignment

The goal of this assignment is to add new networks to the host, configure the pfSense firewall, clone server templates, configure network settings, and establish user roles and permissions.

## Steps from the Process

### 1. Adding New Networks

- Added DMZ and MGMT networks to the host.
- Connected new network adapters to the pfSense firewall.
- Selected appropriate subnet/network addresses and assigned IPs to the pfSense interfaces.

### 2. Cloning Rocky Template for Web Servers

- Cloned the Rocky Template to create web01-yourname and web02-yourname servers.
- Placed them on the DMZ network.
- Configured appropriate IP addresses/settings.
- Installed Apache as the web service.
- Created a simple web page on each server with myname and servername.

### 3. Cloning Ubuntu Template for Backup and Monitor Servers

- Cloned the Ubuntu Template to create Backup01-yourname and Monitor01-yourname servers.
- Placed them on the MGMT network.
- Configured appropriate IP addresses/settings.
- Configured Firewall settings.
- Allowed both DMZ and MGMT to access the Internet.
- Allowed MGMT and LAN to access DMZ, but not vice versa.

### 4. Creating Users and Roles

- In Active Directory, created 2 groups: webdev and sysadmin.
- Added 2 users to each group.

### 5. Configuring vCenter Roles/Permissions

- Configured roles/permissions in vCenter:
  - webdev group can only access web01 and web02.
  - sysadmin group can only access web01, web02, Backup01, and Monitor01.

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

## Deliverables/Tests

### I. Video Recording

- Demonstrated network configurations and firewall settings.
- Showed that DMZ cannot connect to LAN/MGMT servers using ping.
- Showed that MGMT can access web01 and web02 pages using curl.
- Demonstrated vCenter permission settings for webdev and sysadmin groups.
- Logged into vCenter as a webdev user and showed access to web01 and web02 servers.
- Logged into vCenter as a sysadmin user and showed access to Backup01, Monitor01, Web01, and Web02 servers.

### II. Tech Journal Update

- Added information on adding additional networks to the environment.
- Documented any new firewall setting updates.
- Included other relevant updates to the documentation.

Submit: [Tech Journal Link](insert_link_here)

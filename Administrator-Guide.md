
## Quick Navigation

| [HOME](https://deonpollard.github.io/SmartBackup) | [Installation Guide](Installation-Guide) | [Setup Guide](Setup-Guide) | [User Guide](User-Guide) | [Reference Guide](Reference-Guide) | [Administrator Guide](Administrator-Guide) | [Support Guide](Support-Guide) |
| --- | --- | --- | --- | --- | --- | --- |

---

[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/smartbackupops.png)](http://www.acuworkflow.com)

## Enterprise Edition
**SmartBackup** Enterprise Edition includes a set of advanced features, management tools and technical support to achieve the highest levels of scalability, security, and uptime. It reduces the risk, cost, and complexity in deploying, and managing a large compliment of Smartsheet users.

The Administrator can optionally select sysadmin mode which: 

### automatically provision Users
Unlike the Business Edition where each Smartsheet User requiring backup must be manually defined to SmartBackup, the Administrator can select sysadmin mode which will allow you to automatically provision Users from Smartsheet directly. 
In non sysadmin mode each User must obtain his/her APIToken which grants access to their data.  The API Token is then defined to SmartBackup with other User details which allows SmartBackup to backup/export/archive data for that user using the AIPToken.
In sysadmin mode a sysadmin token is used and API User Tokens no longer required.

### automatically provision Backup Vaults
Unlike the Business Edition where each Smartsheet User requiring backup must manually defined a Backup Vault for each User, the Administrator can select sysadmin mode which will allow you to automatically provision Backup Vaults for each user.

##Backup Vault
The standard name for a provisioned Backup Vault is **zz!~! SMARTBACKUP Vault do not delete!**

When automatically creating Backup Vaults for each User a set of rules are applied:
- If a VaultID is provided, it is checked for validity and that it links to a Workspace with the standard name.
- If VaultID is not provided or invalid a scan is done to see if a Workspace with standard name exists, if so VaultID and links are updated respectively
- If no Workspace can be found, a new Backup Vault with standard name is created and VaultID and links updated respectively.

When automatically deleting Backup Vaults for each User a set of rules are applied:
- If a VaultID is provided, it is checked for validity and that it links to a Workspace with the standard name.  If so, it will be removed and VaultID and links are removed.
- If VaultID is not provided or invalid a scan is done to see if a Workspace with standard name exists, If so, it will be removed and VaultID and links are removed.

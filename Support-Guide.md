
# NOTE

>This documentation has been **deprecated!** While we will no longer update this documentation set,
>it will remain available for a short time while users transition to the new documentation site.

>To see SmartBackup’s current documentation, go to and bookmark [https://docs.acuworkflow.com](https://docs.acuworkflow.com)

---
---
## Deprecated Documentation below


![Image of SmartBackup Banner](https://github.com/deonpollard/SmartBackup/blob/master/images/banner.png)

## Quick Navigation

| [HOME](https://deonpollard.github.io/SmartBackup) | [Installation Guide](Installation-Guide) | [Setup Guide](Setup-Guide) | [User Guide](User-Guide) | [Reference Guide](Reference-Guide) | [Support Guide](Support-Guide) |
| --- | --- | --- | --- | --- | --- |

## Table of Contents
1. [Release Notes](#Release-Notes) - *record of releases*
1. [Enterprise Edition](#Enterprise-Edition) - *considerations*
1. [Messages](#Messages) - *list of messages displayed*

---

# Release Notes

## SmartBackup V4.2.0  (24 August 2021)
``` Latest stable release - Update release```
1. Fix Vault Backup Folder - Truncate username plus datetimestamp because Sheetname length that cannot exceed 50 chars.
1. Fix Archive to translate special characters in sheet names not allowed in filesystem " \ / : | < > * ?

## SmartBackup V4.1.0  (17 July 2021)
``` Update release```
1. EE change in how we obtain the User list. Now based on the groupAdmin email… in other words when we pull the Userlist from Smartsheet we use the groupAdmin user to check for a license instead of the first user as previously the case.
1. Improve Logging in Backup.  It will rotate on 3 Backup Log files (switch automatically to the next when > 5MB)
    -	One can optionally invoke with parameter backup.exe -l=warning or –log=warning where “warning” can also be info or debug each with more information
    -	It forms a hierarchy: debug, info, warning, error, critical so when choosing  info it will also report warnings, errors or critical
    -	Note that Logging results could be unpredictable if logging turned on and Backup jobs run simultaneously
    -	Also note where previously -l= parameter pointed to a file, now not the case anymore, it will automatically create files in ..data\ and rotate them.  You now use -l= to turn it on and select a level of logging.  Hope it make sense.


## SmartBackup V4.0.0  (25 June 2021)
``` Major release```
1. Include minor fixes release v3.3.7  (11 June 2021) and v3.3.8 (17 June 2021)
1. Archive component now sysadmin enabled which means you only need sysadmin token for archiving
1. New Automation component allowing interaction with TaskScheduler
1. Improve Console Interface and error handling

## SmartBackup V3.3.6  (17 May 2021)
``` Improvement release```
1. Include stability release v3.3.5  (6 May 2021)
1. Fixes and improvements - Improved Regex checking on folder and sheet names for invalid characters when exporting
1. Improve Installation process and better error checking for api returns
1. For SysAdmin Users, only include active and add the rest with Smartsheet status

## SmartBackup V3.3.4  (2 May 2021)
``` Major functional release```

### Feature Updates
| **Component** | **Feature** | **Description** |**Notes** |
| :-: | :-- | :-- |:-: |
| **BACKUP** | SYSADMIN token capability | No more specifying for each user user api token and manually collect and define user details. In sysadmin mode only the single superuser token is required to have access to all users. To configure click on Settings and turn sysadmin in  ``On`` or ``Off`` |:new: |﻿
| **BACKUP** | Auto provision Vaults | No more asking each User to define their own backup Vault. It can centrally be provisioned or removed |:new: |﻿
| **EXPORT** | User Email| Users can now be notified after every Export | :new: |﻿
| **EXPORT** | Major Improvements | Check Sheetname/Folders for special characters. | improvement |﻿
| **CONSOLE** | Range of improvements | Cleanup of the UI, new switches and options | improvement |﻿
| Installation | Installation Process | Simplify and now only offer ```new``` or ```upgrade``` options | improvement |﻿

## SmartBackup V3.3.1  (6 April 2021)
```Include update releases V3.2.1 - V3.2.6 and Beta v3.3.0B on 22 March```

### Feature Updates
| **Component** | **Feature** | **Description** |**Notes** |
| :-: | :-- | :-- |:-: |
| **EXPORT** | SYSADMIN token capability | No more specifying for each user user api token and manually collect and define user details. In sysadmin mode only the single superuser token is required to have access to all users. To configure click on Settings, then Config and turn sysadmin in Export ``On`` or ``Off`` |:new: |﻿
| **EXPORT** | Queue parallel capability | Optional to use but when applied allow Exports to happen in paralel.  Each User or group of users can be associated with a Queue name. By using the ``-q=,<queue-name>`` a particular run will only process that queue. | :new: |﻿
| **EXPORT** | Incremental Export | Though incremental available for Backup this feature now also available for Export | :new: |﻿
| **EXPORT** | Specific request | Previously the list of specific Sheets or Reports was specified via a YML file with limitations.  Now converted to a database table with access via Console so that users can easily add specific entries. | improvement |﻿
| **CONSOLE** | Range of improvements | Cleanup of the UI with Member directory and Specific requests enhancements | improvement |﻿

#### Notes
1. Users can now export:
   - All export everything
   - Outline export only the folder structures
   - Specific export only specific sheets and reports
   - Incremental export only sheets/reports that was changed during x period
1. All of the above available through neat menu in Console or cmdline parameters

---

## SmartBackup V3.2.0 (20 February 2021)
```Latest stable release.  Include interim releases V3.1.1 of 8 Jan and V3.1.2 of 27 Jan 2021```

### Feature Updates
| **Component** | **Feature** | **Description** |**Notes** |
| :-: | :-- | :-- |:-: |
| **Backup** |Add Shares Policy | When backing up a Sheet one can set account wide policy to include/exclude Shares for the backed up sheet.  To configure click on Settings, then Config and turn Shares in Backup ``On`` or ``Off`` |:new: |﻿
| **Backup** |Add Rules Policy | When backing up a Sheet one can set account wide policy to include/exclude Rules/Rulesets for the backed up sheet.  To configure click on Settings, then Config and turn Rules in Backup ``On`` or ``Off`` | :new: |﻿
| **Administration** |More secure API's | More secure API's using OAUTH2 with authorization headers for non SmartSheet services ||﻿
| **All** |Bug fixes and improvements | Better more graceful ways to deal when some of the services are not available <br /> Improving License Administration <br /> Dealing with SMTP errors when site does not allow outbound smtp traffic||﻿
| **Installation** |Improving Installation| Refine way to do Installations, offering the following options <br /> `New Installation` (for people installing for first time or want a complete refresh) <br /> `Standard Upgrade` (for people upgrading from lower release with existing Catalog and settings are retained) <br /> `Special Upgrade`  (reserved for future use to upgrade the in-flight catalog data) | :cool:|


#### Notes
1. Existing Users are advised to choose ``Standard Upgrade Installation`` and un-select the Data checkbox to ensure existing Catalog entries are retained.  Please see :bookmark_tabs: [Installation Guide](Installation-Guide)

---

## SmartBackup V3.1.0 (29 December 2020)
```Enhancements```
1. Bug fixes
   1. Archive, correct counters when archive is set to delete
   1. Backups, Remove Ruleset and rules when creating a copy, one get a double notification, now optional parameter
   1. Exports, If no files in yml config to export it incorrectly overwrite archive status value
1. Enhancements
   1. Exports - rewrite the way the Folder tree is handled
   1. Reporting now to Admin on all License Types
   1. Improve Installation process, now default to New Installation
   1. Add ComputerName to Admin

---

## SmartBackup V3.0.0 (1 December 2020)
```Major Release ```
1. Online License checking
1. Reports Support
1. Major enhancements to export, cater for DRP
> Can now export complete user address space to local storage, maintain folder tree hierarchy

---

## SmartBackup V2.11.0 (16 September 2020)
```Usability improvements - latest stable release```
1. Improve Backup to include backup of automation rules
1. Improve License handling
1. Allow Program to be invoked automatically after successful installation
1. Improved Tenant Editing (form filed validation)

## SmartBackup V2.10.0 (1 September 2020)
> Usability and bug fixes
### Archive
1. Enhance support in config.yml
1. Email Notifications
### Backup
1. Enhance support in config.yml
1. Supertype now zz2.
### Export
1. Deal with MimeTypes for attachments

## SmartBackup V2.9.1 - V2.9.2 (31 August 2020) Internal Releases
1. Bug Fixes
1. Small enhancements

## SmartBackup V2.9.0 (26 August 2020)
```Major release ```
> New Export component
1. Enhance the Console UI

## SmartBackup V2.8.0 (8 August 2020)
> New Web Console UI using micro web framework and reactive web ui
1. Adding a Catalog to keep track of Backups/Archives
1. Integrated Heatmap showing Smartsheet last modifieds

## SmartBackup V2.6.2 - V2.7.0 (25 July 2020) Internal Releases
1. License file
1. Catalog Database
1. Test with mod dates + correlation with changes

## SmartBackup V2.6.1 (20 July 2020)
```Smartsheet cloud enabled backup ```
1. Clean up Tenants fil

## SmartBackup V2.6.1 (20 July 2020)
```Smartsheet cloud enabled backup ```
1. Clean up Tenants file
1. Minor cosmetics email notification

## SmartBackup V2.6.0 (9 July 2020)
1. Fix License for Archive
1. Backup Analyzer Chord Diagram

## SmartBackup V2.5.1 (2 July 2020)
1. Fix API Pagination with more than 100 sheets
1. Fix Backup Sheetname length, can only be 50 chars
1. Lab Heatmap 
1. Rigorous testing with User environment 600-1000+ sheets

## SmartBackup V2.5.0 (22 June 2020)
1. Base Backup routine
1. Include new License checking and email notifications
1. Include Archive as separate routine for now

## SmartBackup V2.4.1- V2.4.4 Internal Releases
### SmartBackup R2.4.4 Minor Release (20 June 2020)
  1. Bring all together, integrated testing
  1. Deal with Installer and new setup for upcoming release
  1. Deal with Figlet not shipping
### SmartBackup R2.4.3 Minor Release (17 June 2020)
  1. Status email Notification
### SmartBackup R2.4.2 Minor Release (11 June 2020)
  1. Ability to archive
### SmartBackup R2.4.1 Minor Release (8 June 2020)
  1. Remove Debugging Option
  1. Add Banner

## SmartBackup V2.4.0 (5 June 2020) Release
1. Enhancements - Track Folder not created
2. Fix Bug - Token treated as string

## SmartBackup V2.3.0 (29 May 2020)
1. Add Incremental Backups
2. Create Windows wizard like Setup install
3. Review Documentation and smarten up

## SmartBackup V2.2.0 (25 May 2020)
1. Improve Logging with message id's
2. Improve run status with Progress bars

## SmartBackup V2.1.0 (25 May 2020)
1. [GitHub Documentation](https://github.com/deonpollard/SmartBackup)

## SmartBackup V2.0.0 (23 May 2020)
1. Major enhancements
   - Concept of Folder within Vault to contain Backup set
   - Improve overall functionality - more parameters
2. Cosmetic Enhancements, program documentation

## SmartBackup V1.0.0 (2 May 2020)
1. Release candidate for SmartBackup from AcuWorkflow
2. Use Smartsheet API's with Python modules
3. Basic sheet copy functionality
4. Using TenantFile to drive backup configuration
5. Early shake-down walkthru 7 May 2020


# Enterprise Edition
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





# Messages
Messages displayed or logged by SmartBackup
Additional information will be logged or displayed for each message; e.g. timestamp, criticality etc.

|MsgID| MsgDescription | Typically displayed when | Corrective action |
|---|---|---|---|
|**sbu100**|*** S M A R T B A C K U P *** service starting...| Happens when you start-up SmartBackup | for info |
|**sbu101**|SmartBackup Tenants file not found or in error, service is shutting down.  .| SmartBackup.csv not found in execution folder or you have not specified a path to it. The tenants file must be present for SmartBackup to work|  Use -t parameter with ``<path>`` to tell SmartBackup where it can find the Tenants file |
|**sbu103**| Tenant Backup started: `<jbloggs@acme.com>` | When the backup for a particular tenant is started | for info |
|**sbu104**| Cannot create backup folder | Folder for the backup set cannot be created in the Vault | Ensure the correct VaultID is in the Tenants file for your designated Vault |
|**sbu105**| Sheet not backed up - exceeded allowed copies | You are using the Free Version and have exceeded the limit of backup copies | Upgrade to License Version, free version only backup ``3`` sheets |
|**sbu106**| Sheet not backed up - older than actual incremental difference of | SmartBackup detected a sheet you are the Owner of but its modification date excludes it from being backed up | for info - monitor; if you want to include up the ``-d`` parameter |
|**sbu107**| Now backing up sheet: | Eligible sheet found that will be backed up | for info|
|**sbu108**| Result from backing up:| Result from the backup api operation, usually should be 'message': 'SUCCESS', 'resultCode': 0 | for info except when not success |
|**sbu109**| Tenant Backup ended: | When the backup of a particular tenant has ended | for info |
|**sbu110**| *** S M A R T B A C K U P *** service shutting down... | Backup is finished | for info |
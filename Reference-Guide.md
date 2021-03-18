
1. [Editions Section](#Editions) - introducing the different **Editions** within SmartBackup
1. [Backup Section](#Backup) - reference guide for **backups**
1. [Archive Section](#Archive) - reference guide for **archiving**
1. [Export Section](#Export) - reference guide for **exports**
1. [Additional Considerations Section](#Additional) - additional considerations **SmartSheet**

---

# Editions
Since its first release **SmartBackup** is positioned as one of the leading backup solutions for Smartsheet. There are different editions of the product, depending on your needs, with differing capabilities as outlined further in this Reference Guide.
> **SmartBackup** is offered in three Editions, one free and two commercial editions to accommodate the unique feature and price requirements of organizations and individuals.
 
:one: **Starter Edition** is the free edition that includes most capabilities to help you get started.<br />
:two: **Business Edition** delivers fully featured backup capabilities for individuals, workgroups, typically up to mid-tier Organizations.<br />
:three: **Enterprise Edition** is ideal for situations requiring volume-discounts, larger scale deployments and enterprise flexibility. <br />

#### Starter Edition
> You can download from [acuworkflow](https://www.acuworkflow.com). This completely free product allows one to try it out without any obligations.  The great thing about the Starter Edition is that there is no trial or time limit so you can experience it for as long as you like.  Understandably it is the most basic version and it has built in soft restrictions.

#### Business Edition
> You can purchase this directly from [acuworkflow](https://www.acuworkflow.com). This version is packed with features and should cater for most of the situations you encounter.

#### Enterprise Edition
> You can only get the Enterprise Edition through volume licensing agreements. Please contact [acuworkflow](https://www.acuworkflow.com).

### SmartBackup Platform

*The SmartBackup Platform primarily consist of the following components:*
```
Backup:
Make an exact copy, preserving your formats, links, rules, attachments, 
a feature not available from standard SmartSheet backups.
```
```
Archive
Drain your Backup Pool automatically to a file-store residing 
outside SmartSheet.
```
```
Export
On-demand or scheduled securing of all or individual sheets to
 a file-store residing outside SmartSheet. Ideal for DRP.
```

## Feature Comparison Summary


### Limits and restrictions

| **Component** | **Feature** | :one: **Starter** | :two: **Business** | :three: **Enterprise** |
| :-: | :-- | :-: | :-: | :-: |
| [Backup](#Backup) |# Sheets Backed-Up | 3 |﻿ 2,500 | Unlimited |
| [Archive](#Archive) |# Sheets Archived | None |﻿ Unlimited | Unlimited |
| [Export](#Export) |# Sheets Exported <br /> # Attachments Exported per Sheet| 3 <br /> 3 |﻿ 2,500 <br /> 10 | Unlimited <br /> Unlimited|
| **All** |# of Tenants | 1 |﻿ 5 | Unlimited |

### Premier Operations
| **Component** | **Feature** | :one: **Starter** | :two: **Business** | :three: **Enterprise** |
| :-: | :-- | :-: | :-: | :-: |
| **All** |Once off setup of Users | Manual |﻿ Manual | Manual but automatic provisioning coming soon, it is already available for Export in beta.  Essential when having a number of users otherwise one has to manually source and administrate User API tokens|
| **Backup** |Once off setup of User Vaults | Manual |﻿ Manual | Automatic provisioning planned 2Q'2021 |
| | Can backup?| Sheets |﻿ Sheets | Sheets - coming soon Reports and Dashboards|
| | Can Archive? | Sheets |﻿ Sheets | Sheets  - Reports, Dashboards planned 2Q'2021|
| | Can Export? | Sheets, Reports |﻿ Sheets, Reports | Sheets, Reports - Dashboards planned 2Q'2021|

### Features
| **Component** | **Feature** | :one: **Starter** | :two: **Business** | :three: **Enterprise** |
| :-- | :-- | :-: | :-: | :-: |
| [Backup](#Backup) |Data | :heavy_check_mark: |﻿ :heavy_check_mark: | :heavy_check_mark: |
| |Formulas| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
|  |Formatting| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
| |Attachments| :x: | :heavy_check_mark: | :heavy_check_mark:|
|  |Cell-links | :x: | :heavy_check_mark: | :heavy_check_mark:|
|  |Discussions & Comments| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
|  |Shared Filters| :x: | :heavy_check_mark: | :heavy_check_mark:|
|  |Forms| :x: | :heavy_check_mark: | :heavy_check_mark:|
|  |Automation Rules| :x: | :heavy_check_mark: :on: | :heavy_check_mark: :on:|
|  |Shares| :x: |:heavy_check_mark: :on: | :heavy_check_mark: :on:|
|  |  |  |  |  |
| [Archive](#Archive) |Data | :heavy_check_mark: |﻿ :heavy_check_mark: | :heavy_check_mark: |
|  |Formulas| :x: | :x: |:x:|
|  |Formatting| :x: | :x: | :x:|
|  |Attachments| :x: | :x:| :x:|
|  |Cell-links | :x: | :x: | :x:|
|  |Discussions & Comments| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
|  |Shared Filters| :x: | :x: | :x:|
|  |Forms| :x: | :x: | :x:|
|  |Automation Rules| :x: | :x: | :x:|
|  |Shares| :x: | :x: | :x: |
|  |  |  |  |  |
| [Export](#Export) |Data | :heavy_check_mark: |﻿ :heavy_check_mark: | :heavy_check_mark: |
|  |Formulas| :heavy_plus_sign: | :heavy_plus_sign: | :heavy_plus_sign:|
|  |Formatting| :heavy_plus_sign: | :heavy_plus_sign: | :heavy_plus_sign:|
|  |Attachments| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
|  |Cell-links | :heavy_plus_sign: | :heavy_plus_sign: | :heavy_plus_sign:|
|  |Discussions & Comments| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
|  |Shared Filters| :x: | :x: | :x:|
|  |Forms| :x: | :x: | :x:|
|  |Automation Rules| :x: | :x: | :x:|
|  |Shares| :x: | :x: | :x: |

:on: Configurable
:heavy_plus_sign: Included as part of a Packing-Slip.txt file



### Headlines
1. Backup/Archiving/Export can run Headless(no UI), therefore easy to integrate and automate within existing Enterprise processes.
1. Allow Enterprise automation amongst others with PowerShell scripting, a favorite with Enterprise Administrators
1. Can configure Bulk export from Smartsheet for in-process analytics
1. Enterprises can use some of their standard tooling; e.g. standard schedulers, monitoring systems, automation scripting etc. to manage Smartbackup

---



# Backup
> Backup refers to the copying of a Smartsheet **sheet** from your Home/Workspace/Folder to a designated Workspace within Smartsheet called the **Vault** so that it may be used to restore the original after a data loss event.

## Which sheets are backed up to the Vault?
SmartBackup will automatically determine which sheets to backup.  It is based on the last modification date for every sheet you own.  By default a backup run will include all sheets modified in the last ```5 days```.  This period can be adjusted based on user needs.  Refer to [User Guide](User-Guide).

## How many sheets will be backed up during a backup run?
The scope of sheets changed within the ```5 day period (or period chosen)``` will determine the actual number.

| **Feature** | **Starter** | **Business** | **Enterprise** |
| ------ | ------ | ------ | ------ |
| Scope | All Owned Sheets will be considered| All Owned Sheets will be considered | All Owned Sheets will be considered | 
| Backup | Will only backup the first 3 sheets meeting set criteria | Will backup all sheets meeting set criteria | Will backup all sheets meeting set criteria | 


## What is included for every backed up sheet?
All sheets backed up will be an exact copy from the original barring the following: 

| **Component** | **Feature** | **Starter** | **Business** | **Enterprise** |
| :-: | :-- | :-: | :-: | :-: |
| **BACKUP** |Data | :heavy_check_mark: |﻿ :heavy_check_mark: | :heavy_check_mark: |
| **BACKUP** |Formulas| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
| **BACKUP** |Formatting| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
| **BACKUP** |Attachments| :x: | :heavy_check_mark: | :heavy_check_mark:|
| **BACKUP** |Cell-links | :x: | :heavy_check_mark: | :heavy_check_mark:|
| **BACKUP** |Discussions & Comments| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
| **BACKUP** |Shared Filters| :x: | :heavy_check_mark: | :heavy_check_mark:|
| **BACKUP** |Forms| :x: | :heavy_check_mark: | :heavy_check_mark:|
| **BACKUP** |Automation Rules| :x: | :heavy_check_mark: | :heavy_check_mark:|
| **BACKUP** |Shares| :x: |:heavy_check_mark:| :heavy_check_mark:|

> Automation Rules and Shares is configurable to be backed-up or not
> NOTE: Cell history is not backed-up. 

## What format is the backup sheet?
The backup sheet is an **exact copy** of the original except for Starter Edition.  

For every **Backup run** a folder will be created and all the sheets meeting criteria for a particular Tenant will be saved within.
> Format ```zz2.YYYY_MM_DD_HHMM_tenantid```

Sheets within will be prefixed with id of ```zz2.``` followed by the original name.  Reason for renaming is that it could by name be recognized as a backup copy and because of zz will likely appear last in case the user perform searches.


## Optional Parameters
The following optional parameters can be supplied when you invoke **Backup**

| **Parameter** | **Meaning** | **Example** | 
| ------ | ------ | ------ |
| -d or -days| Backup all Sheets changed within the last -d period | backup.exe -d=40 | 
| -t or -tenantfile| alternative path to the Tenants file | backup.exe -t=c:\myfolder\tenants.csv | 
| -l or -logfile | alternative path to the Log file | backup.exe -l=c:\logs\log.csv | 


---

# Archive
> Archive refers to the archiving(copying or moving) of a backed up **sheet** from your **Vault** to a designated local drive.  Optionally User can specify that the Vaulted(backup copy) be removed during this process.

## Which sheets are archived from the Vault?
SmartBackup will automatically determine which sheets to archive.  It is based on the last backup date for every sheet in the Vault.  By default a archive run will archive all sheets older than ```5 days```.  This period can be adjusted based on user needs.

## How many sheets will be archived up during a archive run?
The scope of sheets older than the ```5 day period (or period chosen)``` will determine the actual number.

| **Feature** | **Starter** | **Business** | **Enterprise** |
| ------ | ------ | ------ | ------ |
| Scope | All Vaulted Sheets(backed up) will be considered| All Vaulted Sheets(backed up) will be considered | All Vaulted Sheets(backed up) will be considered | 
| Archive | Archive not available for Starter | Will archive all sheets meeting set criteria | Will archive all sheets meeting set criteria | 


## What is included for every archive sheet?
All sheets archive is different to the original format.  Mainly due to the fact that it is re-instantiated outside smartsheet environment as an Excel file.  Therefore most Smartsheet features cannot be archived, in part due to Excel incompatibilities and what is available in the Smartsheet API.  

| **Component** | **Feature** | **Starter** | **Business** | **Enterprise** |
| :-: | :-- | :-: | :-: | :-: |
| **ARCHIVE** |Data | :heavy_check_mark: |﻿ :heavy_check_mark: | :heavy_check_mark: |
| **ARCHIVE** |Formulas| :x: | :x: |:x:|
| **ARCHIVE** |Formatting| :x: | :x: | :x:|
| **ARCHIVE** |Attachments| :x: | :x:| :x:|
| **ARCHIVE** |Cell-links | :x: | :x: | :x:|
| **ARCHIVE** |Discussions & Comments| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
| **ARCHIVE** |Shared Filters| :x: | :x: | :x:|
| **ARCHIVE** |Forms| :x: | :x: | :x:|
| **ARCHIVE** |Automation Rules| :x: | :x: | :x:|
| **ARCHIVE** |Shares| :x: | :x: | :x: |

## What format is the archive sheet?
The archive sheet is an Excel XLSX file.  

For every **Archive run** a folder will be created and all the sheets meeting criteria for a particular Tenant will be saved within.
> Format ```zz3.YYYY_MM_DD_HHMM_tenantid```

Sheets within will be prefixed with id of ```zz3.```, followed with ```100``` step up number, followed by the original name.  Reason for renaming is that it could by name be recognized as a archive copy and the step-up number ensure sheetnames(within Smartsheet one can have same name sheets) that are the same are archive as unique files.

## Optional Parameters
The following optional parameters can be supplied when you invoke **Archive**

| **Parameter** | **Meaning** | **Example** | 
| ------ | ------ | ------ |
| -a or -archive| archive all backup sheets older than x days | archive.exe -a=30 | 
| -t or -tenantfile| alternative path to the Tenants file | archive.exe -t=c:\myfolder\tenants.csv | 
| -l or -logfile | alternative path to the Log file | archive.exe -l=c:\logs\log.csv | 


---

# Export
> Export refers to the copying of a smartsheet **sheet** from Smartsheet to a designated local drive.  It is ideal for creating regular copies of your data for snapshot and history purposes.  The major differences between Backup and Export are:

| Characteristic | Backup | Export |
| --- | --- | --- |
| Copy | Backup from Smartsheet to Smartsheet (Vault).  Stay within smartsheet and therefore preserve all | Smartsheet to local drive, therefore some elements are unfortunately lost when exporting |
| Operation | Automatically determined which sheets | User specified |

## Which sheets are exported?
You need to tell SmartBackup which sheets to export unless you are using the `-include=all` option.  In the latter case everything will be exported.

## How many sheets will be exported up during a export run?
User specified.

| **Feature** | **Starter** | **Business** | **Enterprise** |
| ------ | ------ | ------ | ------ |
| Scope | Any sheet can be exported | Any sheet can be exported | Any sheet can be exported | 
| Export | Limited to 3 with 3 attachments each | No limit on number of sheets, soft limit on 10 attachments each | No limit | 


## What is included for every exported sheet?
All sheets exported is different to the original format.  Mainly due to the fact that it is re-instantiated outside smartsheet environment as an Excel file.  Therefore most Smartsheet features cannot be archived, in part due to Excel incompatibilities.  However the exported copy contains more data than the archive copy. 

### Features
| **Component** | **Feature** | **Starter** | **Business** | **Enterprise** |
| :-: | :-- | :-: | :-: | :-: |
| **EXPORT** |Data | :heavy_check_mark: |﻿ :heavy_check_mark: | :heavy_check_mark: |
| **EXPORT** |Formulas| :heavy_plus_sign: | :heavy_plus_sign: | :heavy_plus_sign:|
| **EXPORT** |Formatting| :heavy_plus_sign: | :heavy_plus_sign: | :heavy_plus_sign:|
| **EXPORT** |Attachments| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
| **EXPORT** |Cell-links | :heavy_plus_sign: | :heavy_plus_sign: | :heavy_plus_sign:|
| **EXPORT** |Discussions & Comments| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|
| **EXPORT** |Shared Filters| :x: | :x: | :x:|
| **EXPORT** |Forms| :x: | :x: | :x:|
| **EXPORT** |Automation Rules| :x: | :x: | :x:|
| **EXPORT** |Shares| :x: | :x: | :x: |
:heavy_plus_sign: Included as part of a Packing-Slip.txt file

> Supplied in Packing Instructions a .txt file included in the ZIP archive, hence require some eyes-over when you want to use it for Restore operations
> Export include packing sheets that helps with the import process.

## What format is the export sheet?
The export sheet is an Excel XLSX file contained within a zipped folder.  It will contain multiple folders depending on what is present. For example images and pdf attachments.

For every **Export run** a folder will be created and all the sheets meeting criteria for a particular Tenant will be saved within.
> Format root folder with the tenantid with one or more subfolders ```YYYY_MM_DD```

For every exported sheet a zip file is created with one or more folders within the zip file.  The main contents will be an Excel XLSX file.

## Optional Parameters
The following optional parameters can be supplied when you invoke **Export**
When no parameters are supplied, **Export** scans the data\runtime.yml file to see which sheets or reports must be exported.  Entries of what needs to be exported should be supplied by the User. When you supply the optional -include parameter the data\runtime.yml file is ignored.  In this case the -include determines what needs to be exported.
 


| **Parameter** | **Meaning** | **Example** | 
| ------ | ------ | ------ |
| -i or -include| Export according to the following conditions | export.exe -i=all | 
> This is only introduce from V3.0.0 onwards
> -i=all export everything in the User space and maintain the tree folder hierarchy.  Ideal for a DRP recovery point 
> -i=outline export only the Tree folder hierarchy 



---

# Additional

## Smartsheet Rate Limits
SMARTBACKUP MAKE USE OF THE Smartsheet API and as such are bound by its limitations.
The Smartsheet API currently imposes a rate limit of 300 requests per minute per Access Token. (Smartsheet reserve the right to change this limit at any time.) Certain resource-intensive operations, such as attaching a file or getting cell history, count as 10 requests toward the rate limit. If you exceed this rate limit, subsequent API requests (within a one-minute period) will return a 429 HTTP status code.

## Smartsheet Rapid fire updates
SmartBackup was design to wait on certain conditions to avoid exceeding the SmartSheet limitations, some of which are listed here.
[Dev Guidelines](https://developers.smartsheet.com/blog/smartsheet-api-best-practices)
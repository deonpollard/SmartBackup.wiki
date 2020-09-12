# Backup
> Backup refers to the copying of a Smartsheet **sheet** from your Home/Workspace/Folder to a designated Workspace within Smartsheet called the **Vault** so that it may be used to restore the original after a data loss event.

## Which sheets are backed up to the Vault?
SmartBackup will automatically determine which sheets to backup.  It is based on the last modification date for every sheet you own.  By default a backup run will include all sheets modified in the last ```5 days```.  This period can be adjusted based on user needs.

## How many sheets will be backed up during a backup run?
The scope of sheets changed within the ```5 day period (or period chosen)``` will determine the actual number.

### Specification by License type:
| **Feature** | **Starter** | **Business** | **Enterprise** |
| ------ | ------ | ------ | ------ |
| Scope | All Owned Sheets will be considered| All Owned Sheets will be considered | All Owned Sheets will be considered | 
| Backup | Will only backup the first 3 sheets meeting set criteria | Will backup all sheets meeting set criteria | Will backup all sheets meeting set criteria | 


## What is included for every backed up sheet?
All sheets backed up will be an exact copy barring the following specifications: 

### Specification by License type:
| **Feature** | **Starter** | **Business** | **Enterprise** |
| ------ | ------ | ------ | ------ |
| attachments | No | Yes | Yes | 
| cellLinks -- includes cross-sheet references | No | Yes | Yes |
| data -- includes formatting | Yes | Yes | Yes |
| discussions -- includes comments | Yes | Yes | Yes |
| filters | No | Yes | Yes |
| forms | No | Yes | Yes |
| formats- | Yes | Yes | Yes |
| formulas- | Yes | Yes | Yes |
| ruleRecipients -- includes notification recipients, must also include rules when using this attribute | No | Yes | Yes |
| rules -- includes notifications and workflow rules | No | Yes | Yes |
| shares | No | Yes | Yes |

> NOTE: Cell history is not backed-up.

## What format is the backup sheet?
The backup sheet is an exact copy of the original except for Starter Edition.  

For every **Backup run** a folder will be created and all the sheets meeting criteria for a particular Tenant will be saved within.
> Format ```**zz2.YYYY_MM_DD_HHMM_tenantid```

Sheets within will be prefixed with id of ```zz2.``` followed by the original name.

# Backup
> Backup refers to the copying of a Smartsheet **sheet** from your Home/Workspace/Folder to a designated Workspace within Smartsheet called the **Vault** so that it may be used to restore the original after a data loss event.

## Which sheets are backed up to the Vault?
SmartBackup will automatically determine which sheets to backup.  It is based on the last modification date for every sheet you own.  By default a backup run will include all sheets modified in the last ```5 days```.  This period can be adjusted based on user needs.

## How many sheets will be backed up during a backup run?
The scope of sheets changed within the 5 day period (or period chosen) will determine the actual number.

Specification by License type:
| ------ | ------ | ------ | ------ |
| **Feature** | **Starter** | **Business** | **Enterprise** |
| Consider | All Owned Sheets | All Owned Sheets | All Owned Sheets | 
| Backup | will only backup the first 3 sheets meeting set criteria | will backup all sheets deemed to change according to set criteria | will backup all sheets deemed to change according to set criteria | 
| ------ | ------ | ------ | ------ |

## What is included for every backed up sheet?
All sheets that are backed up will include the following details if they are present in the sheet: 

### Business Edition License
1. attachments
1. cellLinks -- includes cross-sheet references
1. data -- includes formatting
1. discussions -- includes comments
1. filters
1. forms
1. ruleRecipients -- includes notification recipients, must also include rules when using this attribute
1. rules -- includes notifications and workflow rules
1. shares

> NOTE: Cell history is not backed-up.

### Starter Edition License
1. attachments
1. data -- includes formatting
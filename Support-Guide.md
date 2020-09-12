# Messages displayed or logged by SmartBackup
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
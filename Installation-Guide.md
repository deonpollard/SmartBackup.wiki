## Before you start
Before installing SmartBackup, please check that you meet the minimum system requirements.
```diff
+ Microsoft Windows 10
+ Any leading Browser
- Note: we do not yet support installing SmartBackup as a production system on OS X or Linux 
```

If you're planning to run SmartBackup in a virtualized environment contact [acuWorkflow](https://www.acuworkflow.com) for additional guidance.

# Introduction
*SmartBackup* for Windows requires an EXE to run.
Install *SmartBackup* on Backup Machine of your choice.  

The free version carries [restrictions](Reference-Guide). Contact [AcuWorkflow](http://www.acuworkflow.com/smartbackup.html) for licensed version with no restrictions.

# Download and install
1. Download SETUP file from [AcuWorkflow](http://www.acuworkflow.com/smartbackup.html)
2. Run SETUP and follow instructions
   - Choose Full Installation when first time User
   - Choose Custom Installation and un-select Data Files if you are re-installing and want to preserve your previous settings
> Users Upgrading or installing new releases are advised to always perform Custom installation and un-select Data files to preserve settings

## Installation Folder

> The default installation will create a folder structure as follows
```cmd
c:\smartbackup\apps
c:\smartbackup\data
c:\smartbackup\user
```
```
\apps subfolder typically will contain
1. console.exe ~ the user interface for working with SmartBackup
2. backup.exe  ~ the backup component
3. archive.exe ~ the archive component
4. export.exe ~ the export component
5. config.yml  ~ system configuration file
```

```
\data subfolder typically will contain 
1. tenants.csv ~ file containing entries of tenants for which backups needs to be done
2. catalog.db3 ~ database containing catalog entries for backups/archives taken.  In the event of a reset, this file could simply be deleted. 
3. License.txt  ~ License file
4. runtime.yml  ~ Runtime parameters for Export
5. Log.log      ~ Log entries. 

Note 
 Catalog may only appear after first backup
 Log will only appear if logging is turned on
```

```
\user subfolder typically will contain 
1. \archive ~ sub-subfolder in the events archives are taken
2. \export ~ sub-subfolder in the events exports are done
```


---

# Test Version available from Github
Latest test version also available from GitHub

Getting the EXE
```sh
1. click on GitHub Releases toolbar button, usually on left side of screen
2. a screen similar to below will appear
3. click on latest release for example sbu_r2.8 exe and it will be downloaded
4. move to folder of your choice and execute
```
[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/vault04.png)](https://github.com/deonpollard/SmartBackup/releases)
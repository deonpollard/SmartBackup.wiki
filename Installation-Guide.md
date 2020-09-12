*SmartBackup* for Windows requires an EXE to run.

Install *SmartBackup* on Backup Machine of your choice.  

The free version carries restrictions. Contact [AcuWorkflow](http://www.acuworkflow.com/smartbackup.html) for licensed version with no restrictions.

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
1. backup.exe  ~ the backup component
1. archive.exe ~ the archive component
1. export.exe ~ the export component
1. config.yml  ~ system configuration file
```

```
\data subfolder typically will contain 
1. tenants.csv ~ file containing entries of tenants for which backups needs to be done
1. catalog.db3 ~ database containing catalog entries for backups/archives taken.  In the event of a reset, this file could simply be deleted. 
1. License.txt  ~ License file
1. runtime.yml  ~ Runtime parameters for Export
1. Log.log      ~ Log entries. 

Note 
 Catalog will only appear after first backup
 Log will only appear if logging is turned on
```

```
\user subfolder typically will contain 
1. \archive ~ sub-subfolder in the events archives are taken
1. \export ~ sub-subfolder in the events exports are done
```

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
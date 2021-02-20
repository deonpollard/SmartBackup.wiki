## Before you start
Before installing SmartBackup, please check that you meet the minimum system requirements.
```diff
+ Microsoft Windows 10 or Microsoft Windows Server 2016 or later
+ Any leading Browser, which typically are:
  + Chrome-latest, 
  + Firefox-latest,
  + Opera-latest, 
  + IE-11+, 
  + Safari 9+,
  + IOS-9+, Android-4.4+
- Note: we do not support installing SmartBackup as a production system on OS X or Linux 
```

If you're planning to run SmartBackup in a virtualized environment contact [acuWorkflow](https://www.acuworkflow.com) for additional guidance.

*SmartBackup* for Windows requires an EXE to run.
Install *SmartBackup* on Windows Backup Machine of your choice.  

## Choose your installation method
There are a number of ways to install SmartBackup. Choose the method that is best for your environment.
| Install method | Is this right for you? |
| --- | --- |
| Install Starter Edition | This is the fastest way to get SmartBackup up and running. If you're evaluating SmartBackup, use this option and try for free for as long as you like. Starter Edition does not have all the features, see [Reference Guide](Reference-Guide). Do steps 1-3 below using the Starter Edition to install.|
| Install Business Edition | This option uses an installer, and is the most straightforward way to get your production copy up and running on Windows.  Do steps 1-3 below after purchasing a **business edition license**. Please refer to the [Setup Guide](Setup-Guide) for adding license within 7 days of installation. |

#### 1. Download the installer
Head to [AcuWorkflow](http://www.acuworkflow.com/smartbackup.html) and download the installer.

#### 2. Run the installer
Run the installer. Follow the prompts to install SmartBackup. You'll be asked to choose between three installation options
``` ensure the data selection is uncheck if you want to preserve existing settings ```
 
[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/test1.png)](http://www.acuworkflow.com)

| Install option | Is this right for you? |
| --- | --- |
| New Installation | First time Users should always select this option. |
| Standard Upgrade Installation | Existing Users should always select this option and want to preserve existing settings. |
| Special Upgrade Installation | Existing Users should only select this option when advise to do so and want to preserve existing settings. |

##### Standard Upgrade Installation

[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/test2.png)](http://www.acuworkflow.com)


 * Installation directory – this is where SmartBackup will be installed.
 * Full/Custom install – Always select full, unless you are upgrading/re-installing and want to preserve existing settings and the backup catalog
 * SmartBackup will start up in your browser once installation is complete.
> Users upgrading to next release or re-installing are advised to always perform Standard Upgrade installation and un-select Data files to preserve settings.

> New Users or users that want a complete reset are advised to always perform a Full installation.

#### 3. Setup SmartBackup
Please refer to the [Setup Guide](Setup-Guide)



***


## Installation Folders created

> The default installation will typically create a folder structure as follows

```diff
+C:\smartbackup
│   
│   
│
+───apps
│       archive.exe
│       backup.exe
│       config.yml
│       console.exe
│       console.html
│       export.exe
│       tasksched.bat
│
+───data
│       catalog.db3
│       tenant.csv
│       runtime.yml
│
+───user
    ├───archive
    └───export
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
2. catalog.db3 ~ database containing catalog entries for backups/archives taken.  
   In the event of a reset, this file could simply be deleted. 
3. runtime.yml  ~ Runtime parameters for Export
4. Log.log      ~ Log entries. 

Note 
 Catalog may only appear after first backup
 Log will only appear if logging is turned on
```

```
\user subfolder typically will contain 
1. \archive ~ root-subfolder where all archives are stored
2. \export ~ root-subfolder where all exports are stored
```


---

# Test Version available from Github
A test version also available from GitHub

Getting the EXE
```sh
1. click on GitHub Releases toolbar button, usually on left side of screen
2. a screen similar to below will appear
3. click on latest release for example sbu_r2.8 exe and it will be downloaded
4. move to folder of your choice and execute

```
see the following diagram

[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/vault04.png)](https://github.com/deonpollard/SmartBackup/releases)
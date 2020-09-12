Welcome to SmartBackup - the on-demand backup platform powered by [AcuWorkflow](http://www.acuworkflow.com).

[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/smartbackupops.png)](http://www.acuworkflow.com)

# Introduction
**SmartBackup** interoperate in the following areas:
  - **A** Your Smartsheet area; including Home, Workspaces and any arrangement of folders. [Smartsheet info](https://help.smartsheet.com/articles/2478881-access-and-organize-your-work-from-the-left-panel)
  - **B** Your designated Backup Vault Area
  - **C** Your designated Archive storage area
  - **D** Your designated Export storage area

## It does this using the following processes:

1. **Backup** Obtain a list of all your worksheets in **A**, it decides what to backup based on what was recently modified and create a copy of those in **B** the Vault
1. **Restore** Any time you can restore a backup copy from the vault by copying it back to your primary **A** Smartsheet area.
1. **Archive** Optionally a process can be run which takes least recently used Sheets from **B** and manifest it as XLSX sheets in designated **C** area, typically this will be a local filestore.
1.  **Recall** At any time you can recall a archive copy by importing it back into your primary Smartsheet area **A**
1. **Export** At any time you can run the Export component that will export one or more sheets
1. **Import** To re-instate an exported copy

### Making sense of the different options:
| Backup | Archive | Export |
| ------ | ------ | ------ |
| Create an exact copy from source.  Because it is maintained within Smartsheet preserves all settings and formats.  A Workspace within Smartsheet are designated as the Vault containing sets of folders containing the backup copies.  It should be noted that the user does not specify which sheets to backup, it is automatically determined based on date last modified. | Create a Excel based copy of the Vaulted backup to your local drive. Due to Smartsheet restrictions some information are lost like formats, links and formulas.  Optionally, user can decide to delete the Vaulted copy during archiving. | Create a snapshot copy from source to your local drive.  Ideal to create versions or deal with in-moment events.  It lands as a zipped document, containing folder structures with the sheets as XLSX copy with attachments.  Packing sheets are automatically generated to provide as much information as possible for you to successfully re-import the sheet.  User need to indicate which sheets to export. |

## When can it be run:
> Backups, Archives or Exports can be run instantly, on-demand or based on a regular schedule. Obviously your specific environment will dictate your ideal backup arrangement.

| When | Typical actions | 
| ------ | ------ |
| Instantly | Click on **Run Now**  in Console UI or click on the relevant **.exe** from Windows Explorer  |
| On-Demand | Anytime you can Click on **Run Now**  in Console UI or click on the relevant **.exe** from Windows Explorer  |
| [Schedule](#Schedule) | Create a Schedule using Windows TaskScheduler.  Typically this would define a cycle, like daily at 5 or every Wednesday or after a specific event. Taskscheduler can be invoked from the Console UI  |

# Checklist
Before the Backup process can run properly, you should:
- [x] Obtain SmartBackup and install it, see [Installation Guide](installation)
- [x] Obtain a license if you are not using the Free version, see License](license)
- [x] Setup your designated Vault area **B**, see  [Setup and Configuration](setup)
- [x] Configure your Backup Tenants file, see [Setup and Configuration](setup)

# Using the platform
## Home Screen
Invoke Smartbackup by clicking on the desktop shortcut or double click console.exe in the \apps folder.
The following browser view will be shown after a slight delay by the Console Server.  On day zero a warning will be displayed and all values will be unpredictable untill the first backup run is done.
[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/Home.png)](http://www.acuworkflow.com)

## Home Screen Details
[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/Home1.png)](http://www.acuworkflow.com)
1. **Commands** Click to view the Tenants file or Stopping the Console Server. It is a good practice to stop the Console Server when finished.
1. **Menus**
1. **SmartBackup Vault Area.** From Home screen this tile represents a view of the Vault area.  When you click on it, the Tenants view will first be shown from where you can select the Vault of a given Tenant which will take you into the Vault within Smartsheet 
1. **Smartbackup Archive Area.** From Home screen this tile represents a view of the Archive area.  When you click on it, a Windows Explorer view will be opened on the root directory where archives are stored. 
1. **Smartbackup Export Area.** From Home screen this tile represents a view of the Export area.  When you click on it, a Windows Explorer view will be opened on the root directory where exports are stored.
1. **Smartsheet View.** From Home screen this tile represents a view of your Smartsheets.  It refreshes on every backup and maintains a copy of the frequency of your SmartSheet changes.  This information is valuable in determining the optimum backup set.

## Backup Screen
[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/Backup.png)](http://www.acuworkflow.com)


## Backup Screen Details
[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/Backup1.png)](http://www.acuworkflow.com)
1. **Run Now**  Click on this to run Backup on demand.  After a slight delay a message will appear that a Backup process has started.
1. **Schedule** Click on this to view or create a Schedule for backups.  The Windows Task scheduler is use for this purpose.  If set Backups will be run according to the schedule.
1. **Option**  When clicking on the dropdown a slider option becomes visible that you can set.  Backup uses this to determine the backup set.  For example if set to 10 it means backup only sheets that was modified in last 10 days. When using the scheduler or when you invoke the backup component directly this option is effected by using the -d argument.  For example ```backup.exe -d 15``` means backup all sheets modified in last 15 days or ```backup.exe -d 999``` effectively means backup all sheets 
1. **Run Status** Tile shows when last backup was taken.  If any serious errors were encountered a read message will be shown, conversely a green message will be shown.
1. **see previous runs** a calendar view will be shown with entries when last ran for backups/archives or exports
1. **Backups to date** Table view of all backups to date
1. **Source Link** when clicked will show the source sheet within Smartsheet for which the backup was done
1. **Target Link** when clicked will show the backed-up copy within the Vault
1.  **Search** You can search the Backup Catalog

# Schedule
Add DB notes for TaskScheduler


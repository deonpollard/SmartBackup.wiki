# Using it

Welcome to SmartBackup - the on-demand backup platform powered by [AcuWorkflow](http://www.acuworkflow.com).

[![N|Solid](https://github.com/deonpollard/SmartBackup/blob/master/images/process.png)](http://www.acuworkflow.com)

# Introduction
**SmartBackup** interoperate in the following areas:
  - **A** Your Smartsheet area; including Home, Workspaces and any arrangement of folders.
  - **B** Your designated Backup Vault Area
  - **C** Your designated archive storage area

### It does this using the following processes:
1. **Backup** Obtain a list of all your worksheets in **A**, decide what to backup and create a copy of those in **B**
1. **Restore** Any time you can restore a backup copy from the vault by copying it back to your primary **A** Smartsheet area.
1. **Archive** Optionally a process can be run which takes least recently used Sheets from **B** and manifest it as XLSX sheets in designated **C** area, typically this will be a local filestore.
1.  **Recall** At any time you can recall a archive copy by importing it back into your primary Smartsheet area **A**

# Backup Process



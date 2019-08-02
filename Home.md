Welcome to the com.castsoftware.uc.NewViolationsReport wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions & Operation instructions](#Configuration)
- [What results can you expect?](#expect)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension generates **an Excel file with the list of new and fixed violations between the last 2 snapshots**.

This Excel file contains 2 Excel sheets : 
* a summary sheet on the new and fixed violations 
* a sheet with the list of all the new and fixed violations between the last 2 snapshots for the all CAST quality rules that have been checked.

The report can be generated **in 2 ways** :
* Automatically generated **in CAST Management Studio** after a snapshot generation (the extension needs be installed with Server Manager)
* In **a Windows command line executing a batch program** (then it can be automated in schedulers like Jenkins)

<a name="situation"></a>
# In what situation should you install this extension?    
When you need to automatically generate a report with the list of new violations after the snapshot generation : 
* For analysis validation purposes (in CAST Management Studio)
* As deliverable for the project team
* For the continuous improvement use case to automate generate a report in the build/devops chain 

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

For the integration in CAST Management Studio, this extension is compatible with **all AIP versions from 8.3.10** and above, and will be also in future versions.

For the Windows batch program, this extension is compatible with **all AIP versions from 8.3.0** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/resourceALT/raw/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/resourceALT/raw/master/error.png)    | 


<a name="Configuration"></a>
# Configuration instructions & Operation instructions

## FOR THE REPORT GENERATION IN CAST MANAGEMENT STUDIO
1. Register this extension with Server Manager as any other extension.
2. Optional but recommended - Configure the Engineering Dashboard URL in CAST Management Studio
* Open the _Central Database (Dashboard Service) page_ in CAST Management Studio
* Under the _General_ Tab, fill the _URL_ field with the Engineering Dashboard URL following the following format:

http://**[ENGINEERING-DASHBOARD-URL-TO-CHANGE]**/engineering/index.html#AED **[PUT THE NUMBER HERE]**/
See a example below
![Configuration in CAST Management Studio](https://github.com/CAST-Extend/com.castsoftware.uc.NewViolationsReport/raw/master/CMS-URLConfiguration.jpg)

3. Generate a **second** or more snapshot on a different source code from the previous snapshot 
* The report won't be generated in there is only one snapshot (a warning will be issued)


## FOR THE REPORT GENERATION IN A WINDOWS COMMAND LINE
1. Go the _Batch_ folder under this extension installation folder in Programdata
* By default it should be at : _C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.NewViolationsReport.x.x.x\Batch_
2. Under this folder, there is a _README_ file with all the instructions to run the batch program:
* Step 1: Copy and rename the configuration file template
          
          ApplicationName_Config.txt  --> YourAppName_Config.txt
* Step 2: Configure the new configuration file with a text editor
          
          You must keep the same format and key names as in the configuration file template ApplicationName_Config.txt
          The configuration file parameters are described below:
                BatchPath: 		Folder path for this tool
                ReportPath:		Folder path where reports are generated
                ReportLogPath:	Folder where the log files are saved
                ApplicationName: 	Name of the application as registered in CAST MS
                DashboardService: 	Name of the central database (xxxx_central)
                CSSServer: 		Machine name or IP adress hosting the CSS server
                userLogin: 		CAST Storage Service user name (operator)
                database: 		CAST Storage Service database name (postgres)
                EDURL: 		Engineering Dashboard URL root ending with the domain name (ex: #AED0)								
                CCSPSQL: 		Full file path for the psql.exe utility
                SevenZip: 		Full file path for the 7z.exe utility
                StatusMail: 		Obsolete											
                ReportMail: 		Obsolete											

* Step 3: Open a Windows command prompt (cmd)
* Step 4: Go to the folder with the LaunchReportGeneration.bat file
          
          By default it should be at : C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.NewViolationsReport.x.x.x\Batch
* Step 5: Type the following command

          LaunchReportGeneration.bat ApplicationName_Config.txt
          or LaunchReportGeneration.bat MyApplication_Config.txt
          or LaunchReportGeneration.bat C:\MyApp\Config.txt
* Step 6: Check that the execution is successful

          In the command prompt, you should see:
                Generating the CSV Reports
                SUCCESSFUL CSV Generation
                Generating Excel Report on APP_NAME in folder C:\MyReport\Reports
                Microsoft (R) Windows Script Host Version 5.812
                Copyright (C) Microsoft Corporation. All rights reserved.
                
                Report has been generated: APP_NAME - CAST - CI Review - DATETIME.xlsx
                SUCCESSFUL Excel Report Generation

If there is a problem, check the 2 log files in the log folder path for more details								
* Step 7: Open the generated Excel file in the report folder

          APP_NAME - CAST - CI Review - DATETIME.xlsx Excel report should contain 2 Excel sheets : 
                 a summary sheet on the new and fixed violations 
                 a sheet with the list of new and fixed violations between the last 2 snapshots 
          for the all CAST quality rules that have been checked 

Note: it is possible to change the snapshots to compare in the batch file that generate the CSV reports

<a name="expect"></a>
# What results can you expect?

**There is a sample report under the "Batch\Sample" folder in the extension installation folder.**

![Summary Sheet](https://github.com/CAST-Extend/com.castsoftware.uc.NewViolationsReport/raw/master/SampleSummarySheet.jpg)

![List of New Violations](https://github.com/CAST-Extend/com.castsoftware.uc.NewViolationsReport/raw/master/SampleList.jpg)

<a name="KnownIssues"></a>
# Known issues

- None

<a name="Limitations"></a>
# Limitations and potential enhancements

- include a URL link to the fixed violations in the Engineering Dashboard

<a name="RNs"></a>
# Release Notes

## Version 1.0.1 Release Notes
* Small bug fixes in the Excel file generation
## Version 1.0.2 Release Notes
* Small bug fixes and small cosmetic improvements
## Version 1.0.3 Release Notes
* Extension packaging done with an older version of nuget (3.5) compatible with the Extension Downloader.
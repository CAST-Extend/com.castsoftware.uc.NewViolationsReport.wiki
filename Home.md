Welcome to the com.castsoftware.uc.NewViolationsReport wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension generates an Excel file with the list of new and fixed violations between the last 2 snapshots.

This Excel file contains 2 Excel sheets : 
* a summary sheet on the new and fixed violations 
* a sheet with the list of all the new and fixed violations between the last 2 snapshots for the all CAST quality rules that have been checked.

The report can be generated in 2 ways :
* Automatically generated in CAST Management Studio after a snapshot generation (the extension needs be installed with Server Manager)
* In a Windows command line executing a batch program (then it can be automated in schedulers like Jenkins)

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
# Configuration instructions

**FOR THE REPORT GENERATION IN CAST MANAGEMENT STUDIO**
1. Register this extension with Server Manager as any other extension.
2. Optional but recommended - Configure the Engineering Dashboard URL in CAST Management Studio
* Open the _Central Database (Dashboard Service) page_ in CAST Management Studio
* Under the _General _Tab, fill the _URL _field with the Engineering Dashboard URL following the following format:

http://**[ENGINEERING-DASHBOARD-URL-TO-CHANGE]**/engineering/index.html#AED **[PUT THE NUMBER HERE]**/
See a example below
![Configuration in CAST Management Studio](https://github.com/CAST-Extend/com.castsoftware.uc.NewViolationsReport/raw/master/CMS-URLConfiguration.jpg)

3. Generate a **second** or more snapshot on a different source code from the previous snapshot 
* The report won't be generated in there is only one snapshot (a warning will be issued)

**FOR THE REPORT GENERATION IN A WINDOWS COMMAND LINE**
1. Go the _Batch _folder under this extension installation folder in Programdata
* By default it should be : _C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.NewViolationsReport.x.x.x\Batch_

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`MessageQueue.dll_2.1.0`** (version will vary) has been loaded correctly as follow:              

2019-06-13 00:44:13,500 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.msmq.blackboxes\configuration\blackboxes\NET_MSMQ.MessageQueue.blackbox.xml     
2019-06-13 00:44:13,505 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating MessageQueue.dll_2.1.0**     
2019-06-13 00:44:13,674 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.read()     
...    


2) Check that the method `Receive()` is listed in the source methods     :    
2019-06-13 00:44:14,113 INFO  SecurityAnalyzer.TaintedInputAnalyzer .ctor Start search of flaw sources    
2019-06-13 00:44:14,113 INFO  SecurityAnalyzer.Utils FindInputs Start search of flaw sources    
2019-06-13 00:44:14,115 INFO  CastIL.EntryPointFinder FindInputs Starting search of inputs for [cast#lib]Network.read()    
2019-06-13 00:44:14,357 INFO  CastIL.EntryPointFinder FindInputs Inputs:     
 [cast#lib]Network.read() (373)    
... (approx. 350 predefined methods listed)    
 [System.Web]System.Web.UI.ITextControl.get_Text() (0)                    -- end of input predefined methods    
 **[MessageQueue.dll]System.Messaging.MessageQueue.Receive() (1)**            -- custom definition for Receive() is taken into account. The number (1) indicate the number of calls to this methods in application source code.    
...    

<a name="expect"></a>
# What results can you expect?

Dataflow analysis will be enabled correctly for .NET applications using MSMQ client to read message from a queue.    
As a consequence, you may get flaws found in the log, and violations displayed in the Dashboard, as follow:     
![Sample violation with MSMQ message reading as input](https://github.com/CAST-Extend/com.castsoftware.uc.msmq.blackboxes/blob/master/ED_sample_violation.png?raw=true) 

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- define more methods (if other data acquisition methods exist in the assembly System.Messaging.dll)

<a name="RNs"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
*  Define Receive() as input method for training exercise purpose, for sample application found at [MSMQ Sample apps](https://github.com/vishivish18/MSMQ).    
* It can be used in production, provided Receive() is the method used to acquire data from MSMQ.    


## Version 2.2.0 Release Notes
* For future release


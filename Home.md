Welcome to the com.castsoftware.uc.rescanaudit wiki!
Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

## **Introduction**

The Validation Extension executes page displays the results for the application having been run automatically as part of the after_snapshot extensions. The detail of the validation check results and actions are shown and explained below. <br/>Once the validation results have been reviewed the "Delivery advice (by Consultant) can be selected "Ready for Delivery" or "Rework Required".


<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used compulsorily for every application which will be re-scanned through CAST AIP.  


<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.x

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
Source preparation and analysis configuration instructions
FP supported license key to be used.

<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers).

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "Execute" tab of CMS in "Reports and Logs" section with  a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?
This extension contains a set of queries which will be run against the Schema of an application and the output will be delivered in the form of Excel Workbook.<br/>
**Focus of this Extension is:**
The output Excel consists of Summary report for below indicators and the detail reports for few checks: 
* Unreviewed DLMs count 
* Dead Code delta for latest 2 snapshots (in %) : Provides the delta (in percentage) of dead code between two latest snapshots. The check will be passed if delta is less than 5% else failed.
* TQI Variation (in %): Provides the variation (in percentage) of TQI (Total Quality Index) between two latest snapshots. 
* Transferability (in %): Provides the variation (in percentage) of Transferability Health Factor between two latest snapshots.
* Efficiency (in %): Provides the variation (in percentage) of Efficiency Health Factor between two latest snapshots. 
* Security (in %): Provides the variation (in percentage) of Security Health Factor between two latest snapshots. 
* Changeability (in %): Provides the variation (in percentage) of Changeability Health Factor between two latest snapshots. 
* Robustness (in %): Provides the variation (in percentage) of Robustness Health Factor between two latest snapshots. 
* Critical Variation (in %): Provides the variation (in percentage) of Critical Violations between two latest snapshots. 
* Code Lines Variation (in %): Provides the variation (in percentage) of Code Lines between two latest snapshots. 
* Added Quality Rule
* Deleted Quality Rule
* AFP variation in %
* LOC/FP Ratio
* %added code not part of AFP
* Previous AEFP;AETP
* Current FP
* Artifact coverage Current version
* Arififact coverge Previous version
* Empty Transaction Current
* Empty Transaction Previous
* Current AEFP
* Current AETP
* AEFP/AETP ratio: Provides the AEFP vs AETP Ratio. This ratio determines application’s functionality vs the technical aspects.
* Artifact Coverage variation
* Empty Txn Ratio: Provides the ratio of Empty vs non – empty transactions. 


<a name="KnownIssues"></a>
## Known issues
- None

<a name="Limitations"></a>
## Limitations and potential enhancements
- None

<a name="RN"></a>
##  Release Notes

#### Version 1.0.4
- Modified the query to fix the issue for check Empty Transaction current

#### Version 1.0.3
- Fixed the issue for Artifacts Coverage Variation %
#### Version 1.0.2
- Fixed the issue for Artifact coverage current and Previous version,Technologies Not Interacting

#### Version 1.0.1
- Fixed the issue for Common objects, Added Quality Rule,Deleted Quality Rule, AEFP\AETP ratio difference,Artifact coverage,Empty transaction,Artifact coverage Previous,Empty transaction Previous,Technologies Not Interacting
#### Version 1.0.0
- Initial publication



 






Welcome to the com.castsoftware.uc.DLMRule wiki!

Deprecated extension please use https://extendng.castsoftware.com/#/search-results?q=automatic%20links%20validator

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation) 
   - [What this extension Contains](#Contains)
   - [How does it connect/Operate?](#Operate)
- [Dependencies ](#Dependencies )  
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)
- [Version](#VR)

<a name="introduction"></a>
## Introduction
This kit contains basic set of dynamic filter rules which are recommended to be used for reviewing the Dynamic Links. This kit is a starter kit and it is not self-sufficient. The approach is to capture generic patterns over a period of time and share the standard patterns as input to product team. This will help us reduce the number of DLMs in turn reduce the complexity involved in the process. 

<a name="situation"></a>
##  In what situation should you Use this extension?
DLM Validation is one of the important and time-consuming tasks in the process of application analysis through CAST AIP. This extension should be used when you have huge number of dynamic links in your application. 

<a name="AIPcompatibility"></a>
## CAST AIP compatibility
This extension is compatible with:
CAST AIP 8.3.x and above

<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded as per standard documentation mentioned here but do not install this extension using server manager
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
<a name="Contains"></a>
### What this extension Contains
This extension contains %.dlm.xml files with rules for standard patterns identified over a period.
<a name="Operate"></a>
### How does it connect/Operate?
This is a User Community Extension which contains the dlm.xml file.Download the extension but do not install this extension using server manager. You will find the %.dlm.xml file which need to be added in CMS Production Common tab. Once included, you need to re-run the analysis.
Note: You can first test the patterns for your application and then configure it in CMS.

<a name="Dependencies "></a>
## Dependencies
This extension does not have any dependency on any other extension

<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
### Enhancement
The first release of this extension is focused mostly on Java and Database. As and when we encounter more generic patterns for more technologies, we will have new releases coming in.
Please feel free to share any generic pattern you think should be part of this extension and any other feedback you feel will make it extension better.

<a name="VR"></a>
## Versions
Version 1.0.0
Version 1.0.1
Version 1.0.2(Updated rules in files)

<a name="RN"></a>
##  Release Notes


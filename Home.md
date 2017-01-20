Welcome to the BIRT-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "BIRT Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# 1. Description
This extension analyzes BIRT Report Files.

The Extension should be used in the following situation:
* The application boundary has BIRT Report files and that should be covered for Function point computation
* The Extension is a UA. Since it is a UA/UI, the Extension is intended to extend the technology coverage of CAST AIP for the following technology: Business Intelligence and Reporting Tools (BIRT)

## 1.1 Version
The list below indicates the current version of Extension and history of versions.
* Version: 1.1
* Date: 15-Sep-2016
* Key Notes: Current version

## 1.2 Use Cases
* Technology: BIRT Reports
* Techno Type: Reports
* KD: Yes
* FP Count: Yes
* Sizing: Yes
* Quality: No

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives list of CAST AIP configuration where Extension has been implemented: 

* CAST AIP Release: 7.3.x Where X>=7.3.6
* Has previously worked: Yes
* In Version of Extension: 1.1 version (current)

---

* CAST AIP Release: 8.x
* Has previously worked: Yes
* In Version of Extension: 1.1 version (current)

---

* CAST AIP Release: Quality Rules
* Has previously worked: No
* In Version of Extension: 1.1 version (current)

## 2.2 Other Technology Compatibility
No additional information is available

## 2.3 Recent Implementation
* Date: April 2011
* CAST Version: 7.0.x
* Extension Version: V1.0
* Key notes: raised an interest: Infosys (TBC), Michelin (see FR PS)

* Date: September 2016
* CAST Version: 7.3x, 8.x
* Extension Version: V1.1
* Key notes: 1.1 version (current)

# 3. Prerequisites & Installation
## 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension:
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
* You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
* Once extension is selected for installation, click the Next button to continue.
* The CAST schema installation options will now be displayed.
* Click to Proceed to start the installation.
* On completion of the CAST schema installation process, your chosen extensions will also have been installed
Installing an extension with existing CAST schemas
Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
Once extension is selected for installation, click the Next button to continue.
The CAST schema installation options will now be displayed.
Click to Proceed to start the installation.
On completion of the CAST schema installation process, your chosen extensions will also have been installed
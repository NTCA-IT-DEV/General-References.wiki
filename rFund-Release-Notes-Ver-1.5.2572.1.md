## Version 1.5.2572.1 (20180128.1) - Jan. 28, 2018

* [INTRODUCTION](#introduction)
* [DETAILS](#details)
* [FEATURES](#features-updates)
* [KNOWN ISSUES](#known-issues)
* [ISSUES RESOLVED IN THIS RELEASE](#issues-resolved-in-this-release)



### INTRODUCTION
rFund (R&S Funding) web application tool is developed for the NTCA R&S Staff. The tool provides R&S the ability to track and manage NTCA Members Notional Account that have opted to prefund their R&S surcharge contributions. The R&S surcharge is owed by all Members participating in the plan and equals 50% of the contribution rate (as of August 2015) multiplied by the current eligible pension payroll amount. This will be calculated by the billing system (currently Benefit Connector but it will be Ariel in the future). Members that opted to prefund will have their surcharge paid from the Notional Account and be exempt from Variable Rate PBGC Premiums. The Notional Account refers to the balance of money remaining from prefunding contributions minus surcharge contributions plus interest. It will need to be tracked for each Member.

### WHATS INCLUDED IN VERSION 1.5.2572.1?
* 3 Fixes from Known-Issues



### DETAILS
>* Release Date: **Jan. 28, 2018**
>* Version: **1.5.2572.1 (20180128.1)**
>* Site : http://NCPROD (Internal Application) 



### FEATURES (UPDATES)

||Description|
|----|-----|
|*|*|



### FEATURES (NEW)

||Description|
|----|-----|
|*|*


---


### KNOWN ISSUES

| |Description of Known Issues|
|-----|---------------|
|1|**Bug 3436 (TFS Work Item#)** - Debit/Credit Surcharge (Page) ‐ Available Billing drop-down options are not populating with the corresponding months and year(s). Should display a month and year (October 2017, November 2017 in list form i.e. drop down should be able to handle future dates) for all billed amounts that have not been applied in Benefit Connector.  (**Root Cause**) Drop-down list item contained a null value due year change and unspecified max years to calculate against the date listing| 
|2|**Bug 3436 (TFS Work Item#)** - Debit/Credit Surcharge (Page) ‐ Applied Billing Surcharges dropdown options are not populating previously applied surcharge(s).  Should display an option for all months (January 2017, February 2017 in list form i.e. drop down should be able to handle future dates) that have been previously applied in rFUND.  (**Root Cause**) Drop-down list item contained a null value due year change and unspecified max years to calculate against the date listing  |
|3|**Bug 3438 (TFS Work Item#)** - Apply Interest (Page) ‐ Details section displays incorrect interest year.  (**Root Cause**) The year value displays the current system year and not the listed year previously applied against the chart |





### ISSUES RESOLVED IN THIS RELEASE

| |Resolved|
|-----|---------------|
|1|**Bug 3436 (TFS Work Item#)** - Debit/Credit Surcharge (Page), Available Billing drop-down option now displays the list of available billing data from Benefit Connector and each item displays month(year).  The drop-down option is dated until December(2020) or up to 3 years.
|2|**Bug 3436 (TFS Work Item#)** - Debit/Credit Surcharge (Page), Applied Billing Surcharge drop-down option now displays the list of previously applied surcharges dates, and each item displays month(year) or up to 3 years.|
|3|**Bug 3438 (TFS Work Item#)** - Apply Interest (Page) ‐ Details section now displays the current year base on previously applied interest rate|




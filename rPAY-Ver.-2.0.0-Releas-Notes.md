## RELEASE-1 VER 2.0.0 - January 25, 2016

* [INTRODUCTION](#introduction)
* [DETAILS](#details)
* [FEATURES](#features-updates)
* [KNOWN ISSUES](#known-issues)
* [ISSUES RESOLVED IN THIS RELEASE](#issues-resolved-in-this-release)



### INTRODUCTION
rPAY is a web-based application used to record and track the status of illustration requests and payment requests associated with the R&S Program. rPAY provides R&S staff the information they need to quickly and efficiently manage production data, and provides tool and information to support groups such as BRU Reps, and MRMs.

### WHATS INCLUDED IN VERSION 2.00?
* 10 Feature Updates
* 21 New Features
* 7 Fixes from Known-Issues


### DETAILS
>* Release Date: **January 25, 2016**
>* Version: **R2 - 2.0.0**
>* Site : http://NCPROD (Internal Application) 



### FEATURES (UPDATES)

||Description|
|----|-----|
|1| Specialist Payment Report : Quality field is now based on the new QA Rating metric.|
|2| Specialist Payment Report : Removed Total Event Fields.|
|3| Specialist Request Report : # of Events will now show the correct event count.|
|4| Payment Log Details PASS/FAIL : Moved Date-To-Bank control field in PASS/FAIL step.|
|5| Request Log Details : Record status indicators formating and alignment update.|
|6| Payment Log Details : Record status indicators formating and alignment update.|
|7| Payment Log/Request Log Details : Added failed note comments in time-line and note history|
|8| Participant Details : Update to Member Spouse link between Member Companies|
|9| Request Log Details : Automatic Payment Log Creation conditions update (Retirement, QDRO, Death, Term < $1000)
|10|Payment Log Details PASS/FAIL : Updated the Bank Validation requirements without automatically updating current record.|



### FEATURES (NEW)

||Description|
|----|-----|
|1|Payment Log Details : Added the QA Rating Field in QA History table|
|2|Payment Log Details PASS/FAIL : Added QA Rating Controls to PASS/FAIL step.|
|3|Request Activity Tracking Report : Added the new Weekly Activity Report format.|
|4|Request Log Details (Sr. Specialist Access) : Added the 'Return-To-Specialist' functionality; allows users to return Request Log to Specialist without failing.|
|5|Payment Log Details (Sr. Specialist Access) : Added the 'Return-To-Specialist' functionality; allows users to return Payment Log to Specialist without failing.|
|6|Payment Log Details : Added the Special Check Amount field|
|7| Specialist Payment Report : Added the Actual Pension field|
|8|Specialist Payment Report : Added the Special Check Amount field|
|9|Request Inventory Report : Modified the ReqId field to Total Events|
|10|Specialist Payment Report : Replaced the # Of Failed fields to Participant Last Name field|
|11|Payment Log Details : Added the New Payment Log validation that requires Payment Type for every new log.|
|12|Payment Log History : Added the 'CREATE PAYMENT' option to a completed Request Log with existing Payment Log.|
|13|Participant Search : Added the keyboard 'Enter' function to the search button.|
|14|Payment/Request Log Details (Automatic Log Creation) : Added the Projected Payment Date 45 or greater from Mail Date that falls on Thursday.|
|15| Payment Log Details : Added the ability to create a payment invoice.|
|16|Payment/Request Log Details : Added the ability for Sr. Specialist to QA Invoices in Log Details and Cancel/Restore Invoices|
|17|Invoice Log History : Added the ability for Sr. Specialist to Cancel Open Invoices (Any Request/Payment Log that passed QA)|
|18|Invoice Activity Report : Added the ability to Query Reports that are Closed, Open, or Canceled|
|19| Invoice Activity Report : Added the ability for BE users to Close any Open invoices and save to PDF|
|20| Payment Log Details : Added De Minimis and Annuity Purchase Payment Types.|
|21|Payment Log Details (DATA CONVERSION) : Converted and Merge De Minimis and Annuity Purchase data.|


---


### KNOWN ISSUES

| |Description of Known Issues|
|-----|---------------|
|1|Timeline logs with older dates are not visible|
|2|Duplicate Request Log Event Edit records created when pressing the 'Enter' key|
|3|Multiple Print dialog are showing after pressing 'Cancel'|
|4|Payment Logs : Final Comp. Received field on new Payment Log record.|
|5|Payment Inventory Report : fixed AltId field to save correctly on Payment Log creation.|
|6|Request Log Details : fixed Automatic Payment Log creation base on WorkType Actuals, Sum is less than $1000, and Active Events|
|7|Participant Details : fixed Member Company, Term/Hired Date, and Pension data for participant with multiple records.|



### ISSUES RESOLVED IN THIS RELEASE

| |Resolved|
|-----|---------------|
|1| Timeline logs : older logs are now visible.|
|2|Request Log Event Edit : fixed the record duplication when pressing the 'Enter' key.|
|3| Chrome Print Dialog : fixed the recurring multiple print dialog after 'Print' or 'Cancel' is pressed.|
|4|Payment Logs : Final Comp. Received field on new Payment Log record.|
|5|Payment Inventory Report : fixed AltId field to save correctly on Payment Log creation.|
|6|Request Log Details : fixed Automatic Payment Log creation base on WorkType Actuals, Sum is less than $1000, and Active Events|
|7|Participant Details : fixed Member Company, Term/Hired Date, and Pension data for participant with multiple records.|



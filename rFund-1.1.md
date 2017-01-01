## Version 1.1 - Dec. 31, 2016

* [INTRODUCTION](#introduction)
* [DETAILS](#details)
* [FEATURES](#features-updates)
* [KNOWN ISSUES](#known-issues)
* [ISSUES RESOLVED IN THIS RELEASE](#issues-resolved-in-this-release)



### INTRODUCTION
rFund (R&S Funding) web application tool is developed for the NTCA R&S Staff. The tool provides R&S the ability to track and manage NTCA Members Notional Account that have opted to prefund their R&S surcharge contributions. The R&S surcharge is owed by all Members participating in the plan and equals 50% of the contribution rate (as of August 2015) multiplied by the current eligible pension payroll amount. This will be calculated by the billing system (currently Benefit Connector but it will be Ariel in the future). Members that opted to prefund will have their surcharge paid from the Notional Account and be exempt from Variable Rate PBGC Premiums. The Notional Account refers to the balance of money remaining from prefunding contributions minus surcharge contributions plus interest. It will need to be tracked for each Member.

### WHATS INCLUDED IN VERSION 2.00?
* 2 Feature Updates
* 1 Fixes from Known-Issues


### DETAILS
>* Release Date: **Dec. 31, 2016**
>* Version: **1.1.0**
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
|*|*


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



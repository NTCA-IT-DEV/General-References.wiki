### <a href="https://ntcasystems.visualstudio.com/BroadbandPAC/_testManagement?planId=2439&suiteId=2440&_a=tests"> How-To Setup Exploratory Tool Plugin Video Tutorial</a> 

>**IMPORTANT:**   If this is your first time using this tool, please follow the video tutorial above.  The login credentials for this tool is the same  
> itdevtestuser001@outlook.com

### Key Goals: Sprint 2 - Day 4 Exploratory Test

####DAY-1
* Re-Test ACH Account Create/Update/Delete Functionality
* Re-Test New/Save Contribution Functionality
* Re-Test Delete Single Participant / Empty Contribution List Functionality
* Re-Test Summary/Receipt Page Functionality
* Re-Test Email Notification Functionality
* Re-Test User Access Key Encryption Functionality

####DAY-2
* Test New Contribution Validation: Annual Limit
* Test New Contribution Validation: Participant YTD Contribution Status
* Test New Contribution Validation: Previous Contribution List notes number of participants to exceed annual limits
* Test New Contribution Validation: Active Participant does not containe Participants that reached the annual limits
* Test Cancel Pending Contribution


***

**Updates, Fixes, Features**

>**SPECIFIC BROWSER:** Chrome only

>**IMPORTANT:**   Member company contribution records from previous test has been retained. Your company should contain previous contributions.

> **FIXES From Previous Testing**
>* IE 10 + (Internet Explorer) Issues
>* Contribution Amount $ is set higher precision of 0.00.

> **ACH Account Create/Update/Delete**
>* ABA Routing number now accepts leading zero's
>* ABA Routing number is now masked to 9 digits
>* User Access Page Encryption

> **New Contribution**
>* Add Participant Date field validations (Begin/End Dates)
>* Add Participant Date field updates in current Contribution List
>* Minimize Page Reload 
>* Saves Bank account selection
>* Funding Limit validation
>* Participant Year-To-Date Contributions
>* Removes Participants from active list after exceeding funding limit
>* Allows previous CANCELED contribution list
>* Message posted in previous contribution list for number of participants that potentially exceeds funding limits
>* User Access Page Encryption

> **Summary Page**
>* Allows members to cancel pending contributions.
>* Contribution Receipt displays Canceled! or Thank You! message
>* User Access Page Encryption
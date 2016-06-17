### <a href="https://youtu.be/qP38kV6RD3E" target="_blank"> How-To Setup Exploratory Tool Plugin Video Tutorial</a> 

>**REQUIRED:**   If this is your first time using this tool, please follow the video tutorial above.

> * Login account : itdevtestuser001@outlook.com 

>**WHAT IS EXPLORATORY TESTING?** It's a adhoc testing with the purpose to find bugs.  Gives testers the opportunity to freely explore the application with the purpose of discovering bugs and other relative recommendation for improvement while using the tool to collectively capture and document findings.

>* Application Test Site : <a href="https://NCDEV/" target="_blank">NCDEV</a>

### Key Items: Sprint 2 - Day 4 Exploratory Testing


####Highlights
* Re-Test ACH Account Create/Update/Delete Functionality
* Re-Test New/Save Contribution Functionality
* Re-Test Delete Single Participant / Empty Contribution List Functionality
* Re-Test Summary/Receipt Page Functionality
* Re-Test Email Notification Functionality
* Re-Test User Access Key Encryption Functionality
* Test New Contribution Validation: Annual Limit
* Test New Contribution Validation: Participant YTD Contribution Status
* Test New Contribution Validation: Previous Contribution List notes number of participants to exceed annual limits
* Test New Contribution Validation: Active Participant does not containe Participants that reached the annual limits
* Test Cancel Pending Contribution


***

**Updates, Fixes, Features**

>**SPECIFIC BROWSER:** IE10+, Chrome, Firefox



> **FIXES From Previous Testing**
>* IE 10 + (Internet Explorer) Issues
>* Contribution Amount $ is set higher precision of 0.00.

> **ACH Account Create/Update/Delete**
>* ABA Routing number now accepts leading zero's
>* ABA Routing number is now masked to 9 digits
>* User Access Page Encryption
>* Validation message update now contains (Char. Limits are between min#-max#)
>* New Account defaults to Checking as the Account Type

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
>* Page alerts message for contribution with the same dates and amount
>* Field focus after adding a participant contribution
>* Active Participant List reloads after each page update


> **Confirmation Receipt Page(s)**
>* (Text Update - Heading) Contribution from:

> **Maintain Participant List Page**
>* Icon message update next to a new participant with temporary ID
>* (Text Update) Inactive Participants
>* (Text Update) Make Inactive  button

> **Summary Page**
>* Allows members to cancel pending contributions.
>* Contribution Receipt displays Canceled! or Thank You! message
>* User Access Page Encryption
>* Allows direct link to Maintain Participant list
>* (Text Update - Title) Bank Account(s)
>* (Text Update - Title) Manage Participants
>* (Text Update) Transaction description spacing between Receipt and #number
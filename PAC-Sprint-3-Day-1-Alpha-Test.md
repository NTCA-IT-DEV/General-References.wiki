### <a href="https://ntcasystems.visualstudio.com/BroadbandPAC/_testManagement?planId=2517&suiteId=2518&_a=tests" target="_blank"> Goto Sprint 3 - Day 1 Test Case  <-- CLICK HERE</a> 


### Key Goals: 
* Member Access Functionality - Covers Previous Test-Cases (Sprint 1 and 2)


>**IMPORTANT:**   
>* Member company contribution records from previous test case has been deleted.  Your company should start with empty contributions.
>* Submitted contributions will automatically closed every 2 hours - starting @ 9AM on 06/13/2016.  

####DAY-1 (MEMBER ACCESS ACCOUNT)
* Test ACH Account Create/Update/Delete Functionality
* Test New/Save Contribution Functionality
* Test Remove Single Participant / Empty Contribution List Functionality
* Test Summary/Receipt Page Functionality
* Test Email Notification Functionality
* Test User Access Key Encryption Functionality
* Test New Contribution Validation: Annual Limit
* Test New Contribution Validation: Participant YTD Contribution Status
* Test New Contribution Validation: Previous Contribution List notes number of participants to exceed annual limits
* Test New Contribution Validation: Active Participant does not containe Participants that reached the annual limits
* Test Cancel Pending Contribution
* Test Adding/Editing New Participants
* Test Deactivating/Reactivating Participants 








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
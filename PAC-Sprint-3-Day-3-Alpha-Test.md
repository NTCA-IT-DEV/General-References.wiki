### <a href="https://ntcasystems.visualstudio.com/BroadbandPAC/_testManagement?planId=2643&suiteId=2644&_a=tests" target="_blank"> Goto Sprint 3 - Day 3 Test Case  <-- CLICK HERE</a> 


### Key Goals: 
* Submit Credit/Return Contributions
* Cancel Pending Credit/Return(s)
* Review ACH Transfer Log(s)


>**IMPORTANT REQUIREMENTS:**   
>* Complete Sprint 3 Day 1 & 2 Testing prior to starting this test.
>* 2 Access rights required.  Admin Access and Member Access user logins.
>* 2 Different Browsers required.  (Chrome, Firefox, or IE-10+)
>* Your NTCA email login account will be converted to eSolutions Hub Admin / Master User (if this account has not been converted, please complete Day 1 Testing)
>* Pending contributions are processed every 30 minutes.  On top of the hour and 30 minutes after the hour.
>* **Due to recurring File/ACH transfers the test cases are time sensitive from start to finish** 


####DAY-3 (ADMIN ACCESS ACCOUNT)
* Test Contribution Return(s)/Credit
* Review Contribution Receipt on Return/Credit status
* Review ACH Transfer Logs
* Cancel Pending Contribution Return/Credit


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
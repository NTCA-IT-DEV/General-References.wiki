### <a href="https://ntcasystems.visualstudio.com/rFund/_testManagement?planId=3051&suiteId=3052&_a=tests" target="_blank"> -Click here for Day 1 Test Cases-</a> 


### Key Objectives: 

Testing the following items:

* Pre-Funding Contribution functionality 
* Apply Interest functionality
* Apply Surcharge (NEW)
* Create Statement (Monthly, Quarterly, Annually, and Custom) functionality


### Test Site/Assigned Environment

* Chrome Browser
* <a href="http://nctest" target="_blank">http://NCTEST</a>


---
> ### **Reference values below are required for testing**

### Users Member Company 

Use the following member company assigned to you for testing.



|Name|Member Number|Month|
|---|---|---|
|Sarah Sharpe|11722|June|
|Robert Parker|1524|July
|Scott Gardnew|2520|Aug|
|Jenna Houston|14518|Sep|
|Tammy Woody|4515|Oct|
|Chris Brunton|13576|Nov|




***

**Updates, Fixes, Features**

### FEATURES (NEW)

| | Description |-|
|-----|-------|---|
|!|Minimum Month limit change from June to May 2016 for testing purpose only|Test data purposes|
|1|Debit/Credit Surcharge page||
|2|List of available billing data| Billing data loaded from Triune DB Reporting|
|3|Load available month billing data| load selected billing data per month|
|4|Custom functions to submit surcharge amount to NTCA, SMC and FRS||
|5|Apply surcharge data to the billing month|Applies surcharge values to active member pool|
|6|List of applied surcharge data from prior months| Stored applied surcharge data|
|7|Load and preview applied surcharge data ||


### FEATURES (UPDATES)

| | Description |-|
|-----|-------|---|
|1|Statement Layout designed for standard mailing envelopes| Template used for all statement types|


### KNOWN ISSUES (FIXES)

| | ISSUE |FUNCTIONALITY|
|-----|-------|---|
|1|Custom Statement date range running balance issue |Custom Statement Date Range Function|

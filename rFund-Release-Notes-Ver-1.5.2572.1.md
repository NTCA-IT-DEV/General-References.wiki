## Version 1.4.1011.1 (20170826.1) - Oct. 11, 2017

* [INTRODUCTION](#introduction)
* [DETAILS](#details)
* [FEATURES](#features-updates)
* [KNOWN ISSUES](#known-issues)
* [ISSUES RESOLVED IN THIS RELEASE](#issues-resolved-in-this-release)



### INTRODUCTION
rFund (R&S Funding) web application tool is developed for the NTCA R&S Staff. The tool provides R&S the ability to track and manage NTCA Members Notional Account that have opted to prefund their R&S surcharge contributions. The R&S surcharge is owed by all Members participating in the plan and equals 50% of the contribution rate (as of August 2015) multiplied by the current eligible pension payroll amount. This will be calculated by the billing system (currently Benefit Connector but it will be Ariel in the future). Members that opted to prefund will have their surcharge paid from the Notional Account and be exempt from Variable Rate PBGC Premiums. The Notional Account refers to the balance of money remaining from prefunding contributions minus surcharge contributions plus interest. It will need to be tracked for each Member.

### WHATS INCLUDED IN VERSION 1.4.1011.1?
* 1 Feature Updates
* 1 Fix



### DETAILS
>* Release Date: **Oct. 11, 2017**
>* Version: **1.4.1011.1 (20171011.1)**
>* Site : http://NCPROD (Internal Application) 



### FEATURES (UPDATES)

||Description|
|----|-----|
|1| Additional exception clause against Benefit Connector Surcharge/Notional account extraction query to exclude all pending adjustments: (TrueUpRecord = 'N' Or TrueUpBillDate > 1900)|



### FEATURES (NEW)

||Description|
|----|-----|
|*|*


---


### KNOWN ISSUES

| |Description of Known Issues|
|-----|---------------|
|1|Issues from previous update (ver 1.3.826.1).   The result of the new query that excludes surcharge data from NTCA GHP waiver fund shows that it's unable to reconcile surcharge amount against the credit and debit values in Member Surcharge Details page| 





### ISSUES RESOLVED IN THIS RELEASE

| |Resolved|
|-----|---------------|
|1|Fixed surcharge amount to reconcile against the credit and debit values in Member Surcharge Details page|





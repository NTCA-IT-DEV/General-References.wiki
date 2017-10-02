**Application Name:** NTCA Benefit Adoptions (rBill)

**Location:** NCPRODEXT

**Database Location(s):** NCPROD (Postgresql), NCPRODDB (MSSQL)

**Version being retired:** 4.2

**Application Build and location:** rBill 4.1 on Team Foundation Server

**Version being released:** 4.5
**Application Build and location:** rBill 4.1 on Team Foundation Server

**Summary of Changes:**

**Reference Materials**
* Change "R&S Summary Plan Change Announcement" to "R&S Summary Plan Change Announcement 03/07/2016"
* Change "R&S Program Prefunding Information" to "R&S Program Prefunding Information 03/07/2016"
* Add a button titled "R&S Summary Plan Change Announcement (06/30/2017)" that is linked to: https://www.ntca.org/images/stories/Documents/Insurance_Benefits/Retirement_Security/2018_rs_program_specification_changes_june_2017_with_memo.pdf

**FAQ**
* The FAQ "What are the recently announced changes to the R&S Program" needs to be updated
* * In additional to the answer already there, please add "The 6% maximum employee required contribution is removed." to the "Effective 01/01/2018" section.
* * Also, please add "A member company may freeze R&S Program participation to new employees. This is often referred to as a "soft freeze."" to a new "Effective 01/01/2019" section.

**Modeling tab**
* The current warning states "Employee Contribution must be less than Employer Contribution and less than or equal to 6%" and needs to be changed to "Employee Contribution must be less than, or equal to, Employer Contribution.".
* The warning should now only trigger if the EE contribution is greater than the ER contribution. Please make these changes for schedules 1 and 2. In addition, make sure the save feature is not restricted based on that condition.

**Retirement & Security Adoption tab**
* Under the Contributions for Active Employees section there are two popovers that need to be changed from “Participant Contributions may not be greater than 100% of the Participating Member Contributions and may not exceed 6% of Compensation.” To “Participant Contributions may not be greater than 100% of the Participating Member Contributions.”

**Prefunding tab**
* The prefunding tabs and instructions are only available for Staff accounts.  If you are logged in with a member type account, they will not be visible.



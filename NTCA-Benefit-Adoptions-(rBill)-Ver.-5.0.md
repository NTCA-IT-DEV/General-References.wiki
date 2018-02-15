**Application Name:** NTCA Benefit Adoptions (rBill)

**Location:** NCPRODEXT

**Database Location(s):** NCPROD (Postgresql), NCPRODDB (MSSQL)

**Version being retired:** 4.5

**Application Build and location:** rBill 4.1 on Team Foundation Server

**Version being released:** 5.0

**Application Build and location:** rBill 5.0 on Team Foundation Server

**Summary of Changes:**


**FAQ**
* Change question "What is the Anchor Date" to, "What is the Hire Date associated with Variable Rate?"
* * In the answer section, use same language as the Hire Date hover-over. "The Hire Date (formerly referred to as 'Anchor Date') applies to companies who have adopted a variable contribution rate; it is the date that determines which contribution rate applies to an employee based on their date of hire. Employees hired before the hire date will receive the Schedule I contribution rate while employees hired on or after the hire date will receive the Schedule II contribution rate."

* Change question "What is the "Upcharge" shown in the Schedule II section?" to, "What is the Variable Rate Upcharge?”
* * No update needed to the answer currently displayed.

* Change question "Can I exclude newly hired EEs from participating in the R&S Program if my company adopts a variable contribution rate?" to "What is the Soft Freeze provision?"
* * Change answer to, "The soft freeze option is a new provision available beginning January 1, 2019. This option permits employers to exclude new hires from participating in the plan. As an eligibility provision, this can be adopted by an employer at the beginning of a plan year. Similar to the variable rate option, an actuarial surcharge of 20% will be assessed against the payroll of the 'grandfathered group.' Electing the soft freeze option may increase an employer's cost in the plan initially, but costs would likely decrease as existing employees separate employment and new hires are not enrolled in the plan."

* Update question "How is the surcharge calculated?" answer.
* * Delete the first paragraph.
* * Update paragraph 2 to, "The surcharge is 50% of the rate(s) that were in effect in August of 2015. For example: if your employer contribution rate (as of August of 2015) was 8%, ROE was adopted, and the employee rate was 2%, then the surcharge rate is 5.28%: [ 50% * (8% +(10% * 5.5%) + 2%) ] = 5.28%"
* * Remove the footnote / last line.

* Remove the last line/paragraph from the answer section of "What is a 'Benefit Formula'?"

* Change question "What other things should we keep in mind if we are considering adopting a variable contribution rate?" to, "What other things should we keep in mind if we are considering variable rate or soft freeze?"

* Remove the last 4 questions and answers
* * "What are the recently announced changes to the R&S Program?"
* * "What is prefunding?"
* * "Does the entire prefunding amount have to be contributed at one time?"
* * "What happens if my company prefunds and the value of the notional account last more than or less than the expected 12 year timeframe?"


**Projection tab** (new)

New tab added after the Model (and Prefund) tab to calculate and display a members plan costs over a ten year period, with various options for variable rate and soft freeze.

* All data inputs will be populated with values from the "*Default" data model when first entering the page, which is data from the members current coverages, rates, and payroll.
* Up to 20 different data models can be saved, and will expire after 60 days from the last saved date.
* New models can be saved using the "Save As" button.
* The current model can be saved using the "Save" button.
* The current model can be deleted using the "Delete". After which the *Default will be loaded.
* The *Default data model cannot be saved or deleted.
* Saved data models (including the *Default) can be loaded by clicking the model name in the dropdown list.

There are six panels for displaying and updating plan options and rates from the data model.

* Company Data Summary
* * Active Participants
* * * Eligible Participants (Displays total Sched I & II)
* * * Schedule I (#)
* * * Schedule II (#)
* * Active Payroll
* * * Eligible Payroll (Displays total Sched I & II)
* * * Schedule I ($)
* * * Schedule II ($)

* Company Data Projections
* * Projected Growth and Turnover
* * * Total Employee Growth Rate (%)
* * * Turnover Rate (%)
* * Projected Payroll Growth
* * * Payroll Growth Rate (%)

* Company Elections
* * Variable Rate (Yes/No)
* * Hire Date
* * Rule-of-85 (Elected/Not-Elected)
* * Schedule I Contributions
* * * Employer (%)
* * * Employee (%)
* * Schedule II Contributions
* * * Employer (%)
* * * Employee (%)

* Soft Freeze Elections
* * Soft Freeze	(Yes/No)
* * Use Notional Account (Yes/No) [Only displayed if member has prefunded]
* * Soft Freeze Start (Display only. Defaults to 2019 if Soft Freeze elected, else N/A.)

* Company Rates (display only)
* * Surcharge (%)
* * Variable Rate Upcharge (%)
* * SF Upcharge Schedule I (%)
* * SF Upcharge Schedule II (%)
* * Current Year PBGC ($)

* Notional Account [Only displayed if member has prefunded]
* * Prefunded (Yes)
* * Balance Date
* * Balance Amount ($)
* * Projected Expiration (Year in which the prefunding notional account is anticipated to be exhausted based on the variables used in the projection, or None.)
* * Estimated Annual Plan Return
* * * Rate of Return (%)

There are four Ten Year Projection panels with a row for each year, starting with next year (2019).
* All projections are automatically re-calculated when any data input is changed, and no errors exist.
* If errors exist, a warning icon will appear in each projection panel with a popup message:
"Changes have been made since the last projection calculation. Correct any errors and the projections will be recalculated."

* Population Projections
* * Year
* * Schedule I
* * Schedule II
* * Total

* Payroll Projections
* * Schedule I
* * Schedule II
* * Total

* Cost Projections
* * Schedule I Contributions
* * Schedule II Contributions
* * Soft Freeze Upcharge
* * Notional Account Deductions
* * Projected Annual Cost

* Notional Account Projections [Only displayed if member has prefunded]
* * Year
* * Projected Beginning Balance (First year uses the current notional balance value and projects applicable earnings and deductions to estimate the notional account beginning value for this projection.)
* * Notional Account Deductions
* * Projected Earnings
* * Projected Ending Balance


**R&S Program Summary Cost Projection** pop-up panel
* The cost summary can be displayed for a newly loaded or saved model, by clicking the "Cost Summary" button.
* The title is displayed along with the member number and name, and the model name and expire date at the top.
* The summary displays the cost for each of the ten years, and a total for the ten year period with the following data points:
* * Employer Contribution
* * Employee Contribution
* * Rule of 85 Contribution
* * PBGC Premium
* * Contribution Surcharge
* * Variable Rate Upcharge
* * Soft Freeze Upcharge
* * Total Cost

* * Allocated to Notional Account
* * Employee Contribution
* * Total Non-Employer Cost

* * Net Employer Cost
* * Annual Employer % Change

* Assumptions:
* * Initial Total Employee and Payroll Values
* * Schedule I/II contribution rates
* * Soft freeze is effective date (if applicable)
* * Total employee growth rate
* * Turnover rate
* * Payroll growth rate
* * Notional account is funding surcharge [and soft freeze upcharge] (if applicable)

* Also included:
* * Disclaimer
* * Prepared date and time
* * Print and Close buttons
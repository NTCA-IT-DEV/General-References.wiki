**Application Name:** NTCA Benefit Adoptions (rBill)

**Location:** NCPRODEXT

**Database Location(s):** NCPROD (Postgresql), NCPRODDB (MSSQL)

**Version being retired:** 4.1

**Application Build and location:** rBill-AlphaCode on Team Foundation Server

**Location of pre-conversion data backups:** \\ncdata.ntca.lan\depts\ITDEV\Adoptions\ProdBackup\PROD-Public_2017-02-01.backup (Postgresql))

**Version being released:** 4.2
**Application Build and location:** rBill 4.2 on Team Foundation Server

**Summary of Changes:**

Overall
* The FAQs have been updated.
* The Reference Materials have been updated to redirect to 2017 documents.

Forecast Tab
* The conditional summary text at the end of the Schedule I and Schedule II wells ("Your ROE costs are not changing" and "Due to a specification change...") no longer appear, and have been replaced by "If you prefunded by 9/15/2016 the variable rate premium will not be assessed for 2017."
* The PBGC premium have been into two rows: the first "Fixed Rate PBGC Premium" and the second "Variable Rate PBGC Premium".
* PBGC premium popup text has been changed to "PBGC premiums are assessed to members in January of each year.  Members who elect to prefund will only be subject to the fixed rate PBGC premium, otherwise both the fixed rate and variable rate PBGC premiums will be assessed."
* Employer Paid Surcharge for 2018 comes from the MemberFutureSurcharge table in PG database.

Model Tab
* Changed the schedule 1 and 2 column headings to display "2017" and "2018" and "2018 Cost"
* The Rule-of-85 formula was changed from being based solely on ER contributions to include the EE contributions.
* The PBGC premium have been into two rows: the first "Fixed Rate PBGC Premium" and the second "Variable Rate PBGC Premium".
* PBGC premium popup text has been changed to "PBGC premiums are assessed to members in January of each year.  Members who elect to prefund will only be subject to the fixed rate PBGC premium, otherwise both the fixed rate and variable rate PBGC premiums will be assessed."
* Employer Paid Surcharge for 2018 now comes from the MemberFutureSurcharge table in PG database.
* Added text at the end of the Schedule I and Schedule II wells: "If you prefund by 9/15/2017 the variable rate premium will not be assessed for 2018."

Predund Tab
* In the Cash Flow detail the 2016 detail line is no longer be displayed.
* The Prefunding Date defaults to 09/01/2017. Allowed range is from at least 30 days in advanced up to 09/01/2017.




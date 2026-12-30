# Bank Loan Portfolio Data Pre-processing

## Objective
Clean the loan data, add derived fields and generate reports using PySpark and Hive.

## Data
- loandetails.tsv: 621,526 rows, 101 columns.
- actionrecords.tsv: collection actions, with some records split across lines.
- pendingstatus.tsv: 27,394,991 rows of months pending by customer.

## Cleaning
- Loans: trimmed spaces, set blanks to null, removed 668 exact duplicates and
  rejected 49 unusable rows, leaving 620,809.
- Loans: blanked out-of-range ratios, interest rates and dependants.
- Actions: rejoined split lines (5,674,099 complete records, 33,513 fragments
  rejected), then removed duplicates and records without a valid ID or date.
- Pending status: removed invalid rows and summarised to 619,895 customers.

## Derived fields
Age band, loan band, approval year, disbursement ratio, loan-to-cost,
loan count and exposure per customer, latest and maximum months pending,
action count, last action and promise-to-pay count.

## Outputs
- Hive tables: loans_clean, loans_rejected, pending_summary, action_summary,
  loans_full.
- Eight CSV files: six portfolio reports, a delinquency report and a data
  quality summary.

## Findings
- Housing loans (HOU) are about 86% of the sanctioned amount.
- Customers at least one month pending: IMP 25.12%, HOU 20.5%, LND 19.09%.
- EQT customers averaged 14.89 action records, against 8.83 for HOU.

## Assumptions and limitations
- Overdue means latest months_pending > 0.
- The latest status month varies by customer (March 2012 to September 2016).
- PTP is assumed to mean "promise to pay".
- Status and actions are linked by customer, not by individual loan.
- Loans of 1 crore or more are labelled "1Cr+"; amounts are assumed to be rupees.
- City spelling variants were not merged.
- Report layouts are my own, as the brief did not include one.
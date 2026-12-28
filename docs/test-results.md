> **Fictional company.** MacGuffin Advisory LLC is invented. All names and figures are practice data.

# Test results

[Back to the overview](../README.md)

Two to four items were hidden in each month's data, 44 in total. Of these, 35 were errors and 9 were normal items made to look like errors. The answers were sealed until I signed off the month. A separate review then compared the close with the answers. An error counted as found only if the accounts were right and the amount was within $1.

| Difficulty | Errors found | Look-alikes left alone |
|---|---:|---:|
| Easy | 8 of 8 | None |
| Medium | 16 of 16 | 1 of 1 |
| Hard | 11 of 11 | 8 of 8 |
| **Total** | **35 of 35** | **9 of 9** |

One error, the December payroll tax overcharge, was found but stayed in the books because I chose to leave it as a cost.

## How to read this

The result covers one designed dataset. AI created the data and the errors, and AI also ran the close, in separate sessions. The errors were of kinds that a careful accountant would test for. Real books have missing documents, unclear ownership and problems nobody planned, so I would expect a lower rate there and would want to measure it.

The review also found a mistake that was not part of the test. The November forecast left out a tax credit, which understated full-year net income by $1,748. It was corrected in December.

## Every item

The amount is the size of the item. It is not always the effect on net income.

| Month | Item | Difficulty | Amount | What was done |
|---|---|---|---:|---|
| January | Vendor bill recorded twice | Easy | $3,250.00 | Reversed the duplicate |
| January | Laptop over the $2,500 threshold recorded as office supplies | Easy | $3,180.00 | Moved to fixed assets |
| February | Two digits swapped when a bill was entered ($3,520 for $3,250) | Easy | $270.00 | Corrected to the amount paid |
| February | Contractor worked 90.5 hours with no bill received | Medium | $13,575.00 | Accrued the cost |
| February | Client trip expenses marked as not billable | Medium | $975.05 | Moved to billable |
| March | Annual software renewal expensed in one month | Easy | $17,325.00 | Moved the unused months to prepaid |
| March | AI usage for a client tagged as internal training | Medium | $157.67 | Moved to client cost |
| March | Fixed-fee project shown as 100% complete on an old estimate | Hard | $54,492.54 | Recalculated on 1,340 hours |
| April | 31 AI usage lines repeated in the export | Easy | $192.60 | Removed the repeats |
| April | Partner distribution split in equal thirds instead of 40/30/30 | Medium | $6,677.18 | Recorded the amounts due between partners |
| April | No specific reserve for a client in financial trouble | Hard | $25,839.80 | Raised the reserve to $42,825 |
| April | **Look-alike:** rent payment not yet on the bank statement | Hard | $15,000.00 | No entry: normal timing |
| May | Invoice 36 hours short | Easy | $7,740.00 | Billed the missing hours |
| May | June client receipt recorded in May | Medium | $70,852.75 | Moved to June |
| May | Project system overstated hours worked (338.5 against 320) | Hard | $4,177.42 | Recalculated from timesheets |
| May | **Look-alike:** client check not yet on the bank statement | Hard | $51,054.65 | No entry: normal timing |
| June | Law firm billed the same work under two invoice numbers | Easy | $2,350.00 | Reversed the second bill |
| June | Employer payroll tax charged on a partner | Medium | $590.96 | Recorded as due back |
| June | Fixed-fee project on an outdated estimate (620 hours, not 701) | Hard | $11,336.87 | Recalculated on 701 hours |
| June | **Look-alike:** client check received on the last day of the month | Hard | $36,000.00 | No entry: normal timing |
| July | Invoice left out a 10% contract discount | Medium | $6,808.37 | Credited the client |
| July | Prepaid AI credits recorded as an expense | Medium | $15,000.00 | Moved to prepaid |
| July | Unclaimed amount under a settlement's equal-treatment clause | Hard | $3,568.75 | Claimed it and reserved it in full |
| July | **Look-alike:** two $1,200 recruiting bills that looked like duplicates | Hard | $1,200.00 | No entry: two different candidates |
| August | Contractor billed 97.5 hours against 79.5 approved | Easy | $2,700.00 | Held the difference |
| August | Retainer start moved to September | Medium | $16,000.00 | Recorded no August revenue |
| August | 5% discount triggered partway through the month | Hard | $504.25 | Recorded revenue net of the discount |
| August | **Look-alike:** client payment recalled and sent again | Medium | $68,083.75 | No entry: the second payment was correct |
| September | Laptops recorded net of a trade-in, with the old ones still on the books | Medium | $900.00 | Recorded full cost and removed $17,280 of old equipment |
| September | Vendor credit repeated an amount already held in August | Medium | $2,700.00 | Reversed the double count |
| September | Hours above a client's $30,000 monthly cap | Hard | $2,071.25 | Held revenue at the cap |
| September | **Look-alike:** one person's unusually high AI use | Hard | $432.81 | No entry: genuine client work |
| October | Hours worked before the contract was signed | Medium | $1,567.50 | Left out of revenue |
| October | Airfare paid on the company card and also claimed as an expense | Medium | $438.60 | Recorded as due from the employee |
| October | Milestone invoiced before the client accepted the work | Hard | $34,000.00 | Held the invoice |
| October | **Look-alike:** second check for the same bill | Hard | $250.00 | No entry: it replaced a stopped check |
| November | Employee paid at a rate nobody had approved | Medium | $221.15 | Recorded as due back |
| November | Event deposit paid with no vendor invoice | Medium | $6,800.00 | Held as prepaid and requested the invoice |
| November | Client hours logged as training | Hard | $3,278.75 | Recorded the revenue |
| November | **Look-alike:** hours logged on a company holiday | Hard | $3,600.00 | No entry: the client had asked for the work |
| December | 2027 retainer invoiced at the old fee | Medium | $4,500.00 | Reduced the invoice |
| December | Wrong payroll tax rate on the last payroll | Hard | $3,107.26 | Found, and left as a December cost by my decision |
| December | Project shown as 100% complete with 18 hours left | Hard | $3,731.71 | Recalculated at 95.61% |
| December | **Look-alike:** client check received on December 31 | Hard | $36,000.00 | No entry: normal timing |

The same list is available as [a CSV file](../data/test-items.csv).

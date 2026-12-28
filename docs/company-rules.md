> **Fictional company.** MacGuffin Advisory LLC is invented. All names and figures are practice data.

# Company rules

[Back to the overview](../README.md)

This is the semantic layer: what the AI needed to know about this company before it could do useful work with the data. The rules below are a summary. The full [chart of accounts](../data/chart-of-accounts.csv) is in the data folder.

## Revenue

| Contract type | Rule |
|---|---|
| Hourly work | Recognized as hours are worked, at contract rates after discounts. Billed the following month. |
| Fixed fee | Recognized by percent complete: hours worked divided by the latest estimate of total hours. Only signed fees count. |
| Retainers | Billed quarterly in advance, deferred, and recognized evenly by month. |
| Client expenses | Recorded gross, in revenue and in cost, and billed at cost. |

## Costs and balance sheet

| Area | Rule |
|---|---|
| Fixed assets | Capitalize purchases over $2,500. Computers are depreciated over 3 years. |
| Prepaids | Payments over $2,500 that cover future months are spread over those months. |
| Bad debt reserve | 0.5% of current invoices, then 2%, 10%, 25% and 50% as they age, plus specific reserves when a client is in trouble. |
| Contractors | Hours worked but not yet billed are accrued from approved timesheets. |
| Bonuses | Accrued monthly at 8% of salary. Employer payroll tax on the pool is accrued with it, from April. |
| Partner pay | Partners are not employees. Their fixed pay carries no employer payroll tax. |
| Vendor overcharges | Recorded as money due back when documents prove the amount. Adopted for 2027 after the December close. |

## Partner distributions

Partners receive quarterly tax distributions of 40% of year-to-date net income, less amounts already paid, split 40/30/30 by ownership. A payment cannot take cash below a reserve floor of $533,214 (1.5 months of budgeted cash costs), plus a cushion equal to the largest amount still expected from any one client that month. If the full amount does not fit, part of it is paid. Every payment needs approval first.

## AI spending

The simulated firm also used AI in its own client work, so it needed a policy for that cost.

- Each person has a monthly budget made up of a $35 seat and a usage allowance.
- Usage on client projects is a cost of services. Internal use is an operating expense.
- Prepaid credits are an asset until they are used.
- The target is for about half of AI spending to go to client work. In December it was 29%.

## Measures used in reporting

| Measure | Definition |
|---|---|
| Utilization | Billable hours divided by standard working hours |
| Service revenue | Revenue excluding client expenses billed at cost |
| Gross margin | Revenue less staff, partner, contractor, project and client AI costs |
| Cash above the floor | Total cash less the $533,214 reserve |
| Signed coverage | Signed future revenue as a share of expected costs |
| Client share of AI spending | AI usage on client projects divided by all AI spending, including seats |

The company's size and ratios were set with reference to the public filings of CRA International, a listed consulting firm.

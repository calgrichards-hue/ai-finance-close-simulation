> **Fictional company.** MacGuffin Advisory LLC is invented. Every name, client and figure here is practice data.

# A simulated year of AI-assisted month-end closes

I ran the books of a fictional 20-person consulting firm for a simulated year, from the January close through the December year-end. I directed Claude, Anthropic's AI model, to prepare the reconciliations, journal entries, financial statements and forecasts. I made the judgment calls, approved the entries and signed off each month.

The question behind the project was a practical one: how much of a small company's close can AI prepare, and what controls would I want in place before signing my name to it?

## How it was set up

| Layer | In this project |
|---|---|
| **1. The ERP: foundational data** | Bank activity, invoices, bills, payroll, timesheets, expenses and AI usage for each month, posted to a general ledger of about 20,900 lines. Files stood in for exports from a live system. |
| **2. The semantic layer: how this company works** | Chart of accounts, revenue rules by contract type, KPI definitions, capitalization and reserve policies, partner distribution rules and an AI spending policy. |
| **3. The application layer: where AI does the work** | Reconciliations, draft entries, variance analysis, budget comparisons, a rolling forecast and scenario analysis. |

The middle layer is what made the AI useful. A $3,180 laptop coded to office supplies looks normal until a rule says that anything over $2,500 is a fixed asset. [The company's rules are summarized here.](docs/company-rules.md)

Each month had two approval points. No journal entry posted until I approved it, and the month was final only when I signed off on the statements and forecast.

## Testing it

To see whether the process worked, two to four test items were hidden in each month's data. The answers stayed sealed until I had signed off, and a separate review then scored the close.

Across the year there were 35 errors and 9 items that looked wrong but were fine. The close found all 35 errors, at the right amounts, and left the other 9 alone. [Every item is listed here.](docs/test-results.md)

In March, the project system showed a fixed-fee job as 100% complete. It was about 77% complete, because the hours estimate was out of date. Relying on the system would have overstated revenue by $54,493, more than the whole month's net income.

In December, three errors totaling $6,861 almost canceled out. Had all three been missed, net income would have been off by only $593, too little to notice in a budget comparison.

These results show that the process worked on this data. They are not an accuracy rate for real books. AI also generated the data and the errors, and real records are messier.

## How the year turned out

Revenue was $4.62 million against a budget of $5.55 million, and net income was $404,291 against $693,987. The first half beat budget. Client work then slowed, billable time fell from 65% in January to 29% in December, and payroll did not fall with it. The year ended with $1.11 million in cash and a forecast that showed cash dropping below the firm's reserve in May 2027 without new work or lower costs.

![Monthly net income against budget, 2026](docs/images/net-income-2026.png)

## Decisions I made

I agreed with the AI's recommendation on most questions: 72 of the 76 recorded from April to December. These three calls were my own.

In November a client asked to cut its monthly retainer from $18,000 to $15,000. The AI suggested accepting. I countered at $16,500 and the client signed, which is worth $18,000 more over a year than the original offer.

The partner distribution policy did not cover a month when cash could fund only part of a payment. I asked for partial payments down to a cash floor, and that became the rule.

In December the payroll processor used the wrong tax rate and overcharged the firm $3,107. The AI proposed recording it as money due back. I left it as an expense, so it is the one error that was found but not corrected in the books. After the review I set a rule for future cases: record a receivable when documents prove the amount.

[More decisions are listed here.](docs/decisions.md)

## What I would do differently

The forecast was too optimistic for too long. In June it still showed full-year net income of $1.03 million, more than twice the final result, because it kept assuming that billable hours would recover. I would separate signed work from expected work from the first month. [The forecast history is here.](docs/forecast.md)

I would also set up approvals more carefully at the start. In January I approved seven items in one click, and a question inside one of them went unanswered. After that, corrections came to me one at a time.

A real rollout would need work this project did not cover: a live ERP connection, access controls, a second human reviewer and data that nobody designed.

## More detail

- [The December close](december-2026-close/): the full package, with one error traced from source document to financial statements
- [How the close worked](docs/how-it-works.md): the monthly steps, the controls and their limits
- [Month by month](docs/month-by-month.md) and [lessons learned](docs/lessons-learned.md)

The simulated year was run in December 2026.

**Cal Richards**

# Lesson 30 source-to-schedule mapping

B = September 2026 opening; C:N = October 2026–September 2027 monthly,
whole USD. All links below retain their own month's column. Revenue quantities
are units; the price is USD per unit. History uses verified supplied lesson6
opening amounts except newly disclosed zero opening tax payable. Inputs are new
synthetic assumptions. No outputs from other lesson examples are imported.

| Sources row | Meaning | Schedule link in column C (fill right to N) |
|---|---|---|
| 3 | Revenue | `=Revenue!C5` (units × price) |
| 4 | Cost of sales | `=Costs!C4` (revenue × cost ratio) |
| 5 | Cash operating expense | `=Costs!C5` |
| 6 | Depreciation | `=Capital!C5` |
| 7 | Interest expense | `=Debt!C7` (opening debt × annual rate / 12) |
| 8 | Tax expense | `=Tax!C4` (positive pretax profit × rate) |
| 9 | Ending AR | `=WorkingCapital!C7` |
| 10 | Ending inventory | `=WorkingCapital!C10` |
| 11 | Ending AP | `=WorkingCapital!C14` |
| 12 | Ending tax payable | `=Tax!C5` (explicit calculated zero) |
| 13 | Paid capex | `=Capital!C4` |
| 14 | Ending debt | `=Debt!C6` |
| 15 | Borrowing | `=Debt!C4` |
| 16 | Principal repaid | `=Debt!C5` |
| 21 | Equity raised | `=Equity!C3` |
| 22 | Distributions | `=Equity!C4` |

Opening Sources B9/B10/B11/B12/B14/B17/B18/B19/B20 link respectively to
History B6/B7/B11/B12/B13/B5/B8/B16/B17. No forecast use is intended for
Sources rows 17:20. Required zeros must be entered as numeric zeros, not blanks.

Inputs C3:N11: units, cost ratio, cash opex, depreciation, paid capex, borrowing,
repayment, equity raised, distributions. Inputs B20:B25: current-month
collection fraction, ending inventory / COGS, ending AP / purchases, annual
interest rate, tax rate, unit price. These are explicit planning inputs, not
already calculated statement outputs.

WorkingCapital calculates collections, ending receivables, inventory, purchases,
AP and supplier payments. Capital rolls net PPE. Debt rolls principal and
calculates interest independently of closing cash to avoid circular borrowing.
Tax computes pretax income from the operating/debt schedules, tax and paid tax.
Equity records explicit capital movements. Sources **links** these schedules.
Income, Balance and CashFlow use the exact original lesson30 map, copied right.

The independent direct cash comparator (Checks row15) uses collections less
supplier payments, cash opex, interest and tax, then capex and explicit debt/equity
cash movements. It does not solve cash as a balance-sheet plug. Expected
independently computes the same stated business conventions with Decimal
arithmetic; its numbers are teaching expectations, not live Excel observations.

Completeness checks cover nine opening values, nine raw input values per month,
six shared drivers, nine opening Sources links and sixteen forecast Sources links.
Domain checks supplement—not replace—numeric completeness. Period controls compare
all schedule/statement labels to Inputs and Inputs to fixed Readme month labels.
Routing checks compare Sources numbers to intended schedules; coincidentally equal
values can still hide a wrong formula, so inspect formula references too.

# Lesson 21 — Inventory and purchase-value interface

Use the [starter](lesson21-starter.xlsx), [solution](lesson21-solution.xlsx) and
[preserved formula map](../resources/01-Inventory-schedule-build-worksheet.txt).
New physical renditions of the saved example, not recovered original workbooks.
The saved case labels **January–June and July look-ahead** with no specified
year; no year is inferred from other lessons. Quantities are units; value rows
are dollars. This is not lesson 20's service-expense payment case.

## Setup and input map

Save a working copy. Use Automatic calculation in your approved environment;
native Excel was not run here. The 67 blank starter tasks are filled only in
the solution; all saved inputs remain unchanged.

- Assumptions B12 = 12 dollars/unit, B13 = 25% of **next month's** sales,
  B14 = 300 opening units. Revenue B18:H18 = 1000,1200,1500,1300,1600,1800,2000.
- Inventory B4:H4 = Jan, Feb, Mar, Apr, May, Jun, Jul look-ahead. Link B6:H6
  to Revenue row18. July supplies demand only: no July inventory/purchases.
- Follow the linked recipe. B7 `=Assumptions!$B$13`, B9 `=Assumptions!$B$14`,
  C9 `=B12`; fill the carry-forward through G. B10 `=C6*B7`, B11
  `=B6+B10-B9`, B12 `=B9+B11-B6`, B13 `=B12-B10`. Fill through G.
- B16 `=Assumptions!$B$12`; B17 `=B11*B16`, B18 `=B12*B16`. Fill through G.
  Follow saved scene 12: Payables B8 `=Inventory!B17`, fill through G8.
  **Only the purchase-value input row is supplied.** Payment terms and opening
  balance of the implied existing Payables schedule were not supplied for
  this example. Cash settlement is out of scope until those exact inputs are
  available; do not transplant lesson 20 terms or add invented zero payments.

## Worked answers

| Measure | Jan | Feb | Mar | Apr | May | Jun |
|---|---:|---:|---:|---:|---:|---:|
| Opening units |300|300|375|325|400|450|
| Target and calculated closing units |300|375|325|400|450|500|
| Purchases units |1000|1275|1450|1375|1650|1850|
| Purchase dollars / Payables row8 |12000|15300|17400|16500|19800|22200|
| Ending inventory dollars |3600|4500|3900|4800|5400|6000|

Every row13 difference is zero. Supplemental Practice B14 checks numeric
populations, input/purchase domains, independently routed next-month target and
Payables bridge in addition to the original roll-forward (tolerance 0.0000001).

Try in copies and restore: July Revenue H18=2400 → June target600, purchases1950,
Payables G8=23400. Then try wrong G10 `=G6*G7`: roll-forward still zero but
next-month routing check −50 and REVIEW. Wrong Payables G8 linked to ending
stock value, or absent/text/error July demand also REVIEW. Record actual
observations. A zero arithmetic difference alone cannot validate the stock
policy, and this case does not treat negative purchases as returns.

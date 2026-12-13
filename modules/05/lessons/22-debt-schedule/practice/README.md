# Lesson 22 — two-facility debt schedule

Use the [starter](lesson22-starter.xlsx), [solution](lesson22-solution.xlsx),
[original detailed formula and input map](../resources/01-Debt-Schedule-Build-Worksheet.txt)
and [review checklist](../resources/02-Debt-Schedule-Review-Checklist.txt).
New physical renditions, not recovered originals. This is January–June 2027,
month-end dates in B:G, dollars. Do not use debt from lessons 24 or 44.

## Inputs and build order

Save a working copy. Use Automatic calculation in your approved environment;
no native Excel execution is claimed. The starter leaves 114 formula tasks
blank; the solution differs only by filling those tasks as specified.

| Assumptions | Opening principal | Annual rate | Monthly repayment | First repayment |
|---|---:|---:|---:|---|
| Row 4 Term Loan A |300000|8.4%|20000|2027-01-31|
| Row 5 Equipment Loan |0|9.6%|10000|2027-04-30|

Both movements are month-end. B8:G8 contains the six real month-end dates.
B9:G9 all zero, B10:G10 only March D10=120000, remaining cells numeric zero.
Principal repayments are entered positive and subtracted once. Monthly expense
uses opening principal × annual rate / 12, not closing/average principal;
interest is not capitalized. These are illustrative facility terms.

1. Debt_Schedule B3 `=Assumptions!B8` fill through G3. Then establish opening
   links B6/B14; later openings link to preceding closing rows 9 and 17.
2. Follow the saved exact map for B7:B11 and B15:B19, fill through G. Use
   `=MIN(B6+B7,IF(B$3>=Assumptions!$G$4,Assumptions!$F$4,0))` at B8 and the
   corresponding equipment formula at B16. The cap prevents over-repayment.
3. Use B22:B26 sums of the facility lines, B28 `=B22+B23-B24-B25`; fill right.
   Check both facility differences as well as the total. Do not capitalize
   interest or type balancing values into roll-forward results.

| Total row | Jan | Feb | Mar | Apr | May | Jun |
|---|---:|---:|---:|---:|---:|---:|
| 22 Opening |300000|280000|260000|360000|330000|300000|
| 23 Borrowing |0|0|120000|0|0|0|
| 24 Principal repayment |20000|20000|20000|30000|30000|30000|
| 25 Closing |280000|260000|360000|330000|300000|270000|
| 26 Interest |2100|1960|1820|2640|2420|2200|

Interest sums to **13140**. Facility rows 11/19 and total row28 all zero.
The March equipment draw generates no March interest under this policy; April
uses March's closing equipment principal. Practice B14 applies a new numeric,
date/convention and reconciliation guard (tolerance 0.0000001), not a new debt
policy or evidence that interest expense equals cash paid on a particular day.

Test in copies and restore: F4=400000 caps January principal repayment at
300000, January interest still2100, February Term Loan A interest0. Remove the
March draw using **numeric zero**: equipment interest/repayment remain zero.
Delay first equipment repayment to the saved May month-end date: April
principal repayment0, April interest960 and May repayment10000. Deliberately
enter opposing +100/−100 facility check values: total still zero, overall
REVIEW. Blank/text/error draw or shifted month label also REVIEW. Keep actual
observations distinct from these offline worked answers and restore sources.

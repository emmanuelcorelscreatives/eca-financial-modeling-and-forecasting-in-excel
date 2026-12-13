# Lesson 20 — Cash Timing

Use the [starter](lesson20-starter.xlsx), [solution](lesson20-solution.xlsx) and
[original cell-by-cell recipe](../resources/01-Cash-Timing-worked-example-worksheet-recipe.txt).
These files are newly prepared from the saved fictional example, not recovered
original workbooks. January–April 2027 are in C:F, in dollars. This is not
lesson 18's expense build, lesson 21 inventory purchases or lesson 44's case.

## Inputs and setup

Save a separate working copy. Use Automatic calculation in your approved Excel
environment; native Excel was not run for this companion. The starter contains
original inputs and 42 blank formula tasks. The solution fills just those tasks.

| Inputs | January | February | March | April |
|---|---:|---:|---:|---:|
| C5:F5 recognized sales | 10000 | 12000 | 9000 | 11000 |
| C6:F6 services expense | 6000 | 7000 | 5500 | 6500 |

B9 opening AR 3000 and B16 opening AP 2000 settle in January. H5:H6 = 60%/40%
current/next collections; H8:H9 = 25%/75% current/next payments. Enter H11
`=SUM(H5:H6)-1`, H12 `=SUM(H8:H9)-1`. Both checks must be zero.

Enter the recipe's exact January C9:C13 and C16:C20 formulas (opening amounts
settle in full plus the current fraction). In February D9:D13 and D16:D20,
carry the prior closing balances, settle prior activity at the next-month
fraction and current activity at the current fraction. For example D11
`=D10*$H$5+C10*$H$6`, D18 `=D17*$H$8+C17*$H$9`. Fill **February**, not January,
through F. Rows 13 and 20 compare closing balances to the remaining current
activity; keep the original timing-rate anchors. Beginning balances are not
fresh cash or expenses to count twice.

## Worked answers

| Row | January | February | March | April |
|---|---:|---:|---:|---:|
| 11 Collections | 9000 | 11200 | 10200 | 10200 |
| 12 Closing AR | 4000 | 4800 | 3600 | 4400 |
| 18 Supplier payments | 3500 | 6250 | 6625 | 5750 |
| 19 Closing AP | 4500 | 5250 | 4125 | 4875 |

All timing differences in rows 13/20 are zero. Supplemental Practice B14
requires populated numeric inputs/results, valid fractions and reconciled
checks (absolute tolerance 0.0000001); it is not an original worksheet row.

In disposable copies, run and restore these checks. Save observed formulas and
results separately from the worked answers.
- Saved scene 13: H5/H6 to 50%/50% → collections 8000/11000 and closing AR
  5000/6000 for Jan/Feb, payables unchanged. Restore 60%/40%.
- Leave H6 at 40% while H5 is 50% → split check −0.10 and REVIEW. Restore.
- Set H8/H9 to 50%/50% → Jan/Feb payments 5000/6500; services expense unchanged.
- Remove or corrupt C5, or mislink March collections to January sales for the
  prior-month portion: REVIEW, then restore. Do not type over a calculated result.

This reproduces saved input and timing steps, not an integrated cash forecast.
For any live case use correctly mapped recognized sales, services expense and
reconciled opening balances. An ending receivable/payable is not cash.

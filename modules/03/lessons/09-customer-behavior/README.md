# 9. Customer behavior

[Course index](../../../../README.md)

## Learning objective

Model relevant new-business, retention, and customer-timing assumptions without double counting volume.

## Materials

- [Customer Behavior Schedule Build Sheet](resources/01-Customer-Behavior-Schedule-Build-Sheet.txt) — Provides the exact inputs, formulas, checks, and expected demonstration outputs for rebuilding the customer behavior schedule in Excel.

## Standalone customer-to-volume build

Open the [January–June 2027 starter](practice/Customer_Behavior_2027_starter.xlsx)
in Excel and save an editable copy. It includes **Customer_Behavior** with the
supplied assumption values and new-customer inputs, plus the **Volume** destination
tab with January–June headings at B2:G2 and **Forecast units** at A8.
Calculation and destination cells are blank for the build. This is a separate
six-month customer case, not lesson 8’s two-product revenue forecast.

Follow the exact [build sheet](resources/01-Customer-Behavior-Schedule-Build-Sheet.txt).
On Customer_Behavior, enter B2 `=DATE(2027,1,31)` and C2 `=EOMONTH(B2,1)` and
fill C2:G2. Format dates as `mmm-yy`, B5:B7 as percentages, and schedule results
with one decimal for display only. Do not round intermediate formulas.

Enter B12 `=$B$4`, C12 `=B17` and fill C12:G12. Enter these formulas in column B
and fill each through G: B13 `=B12*$B$5`; B14 `=B12-B13`;
B16 `=B13+B14*$B$7+B15*$B$6`; B17 `=B13+B15`;
B18 `=B12-B14+B15-B17`; B20 `=B16*$B$8`.
On Volume, enter B8 `=Customer_Behavior!B20` and fill through G8.
There is no prior growth forecast to add: the link is the complete forecast units
for this standalone case. The source’s instruction to replace a prior growth
formula applies only if your own workbook actually has such a formula.

Expected forecast units, January–June: **410.0 / 433.5 / 463.8 / 500.6 / 543.6 /
592.4** (displayed to one decimal). All B18:G18 roll-forward checks are **0**.
February ending customers are **111.75** before formatting; preserve that precision.
June active customer equivalents display **148.1**. No July or August input is
specified for this case; do not extend the formula range without a separate plan.

Verify the actual workbook results. Test one input at a time, restoring before
continuing: B6 from 50% to 0% gives January active equivalents **97.5**, ending
customers **105**, and forecast/linked units **390**; restore B6 to 50%.
B5 from 95% to 90% gives January retained **90**, lost **10**, active equivalents
and ending customers **100**, forecast/linked units **400**; restore B5 to 95%.
Confirm January returns to **410**, all checks are zero, and Volume links point
to the customer units rather than adding another independent volume forecast.

## Check your understanding

Customer movement now explains changes in activity over time.

## Next lesson

Next, add recurring seasonal patterns without counting growth twice.

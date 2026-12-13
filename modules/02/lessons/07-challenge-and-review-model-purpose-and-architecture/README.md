# 7. Challenge and review: Model purpose and architecture

[Course index](../../../../README.md)

## Learning objective

Diagnose a deliberately altered opening input and restore a reconciled baseline with identifiable hardcodes.

## Materials

- [historical-opening-source.txt](resources/01-historical-opening-source.txt) — Independent fictional opening statement for the practice review.
- [stage-1-practice-and-evidence](resources/02-stage-1-practice-and-evidence.txt) — Exact cell map for reproducing the altered baseline and retaining its review evidence.

## Standalone practice workbook

Download the [as-found starter](practice/lesson07-as-found-starter.xlsx) and save
an editable copy before starting. Use Excel with automatic calculation enabled.
This is the separate **31 Dec 2025, USD thousands** practice case, not the lesson 6
September 2026 whole-dollar baseline. Keep the independent statement above
separate from the workbook; the altered workbook is not proof of its inputs.

The starter opens on **Historical Inputs!B5**. Its six entered balances are
120, 80, **110**, 70, 90 and 140. Inventory’s source cell **C5 is empty**;
C3, C4, C8, C9 and C10 contain `Opening statement, 31 Dec 2025`.
Historical Inputs!B6 contains `=SUM(B3:B5)` and B11 contains `=SUM(B8:B10)`.
Checks!B3 contains `='Historical Inputs'!B6-'Historical Inputs'!B11`.
The expected initial results are **310 / 300 / +10**, respectively.

1. In your suitable Excel environment, inspect those three formulas and compare
   observed results to 310, 300 and 10. Do not overwrite a total or the live check.
2. Record the as-found evidence before changing the input. Compare every balance,
   date and unit with the independent `historical-opening-source.txt` resource.
   Selecting Constants in B3:B11, where supported, identifies B3, B4, B5, B8,
   B9 and B10; B6 and B11 are formulas. You may inspect each cell individually.
3. Correct only **Historical Inputs!B5 from 110 to 100**. Expected recalculated
   totals/check: **300 / 300 / 0**. Then put
   `Opening statement, 31 Dec 2025` in **C5**. Filling C5 alone does not fix 110.
4. Complete the supplied evidence map on Checks!A5:B12: A5 `Stage 1 evidence`;
   A6 `Changed input`, B6 `Historical Inputs!B5`; A7 `As found`, B7 **110**;
   A8 `Source value`, B8 **100**; A9 `Before check`, B9 **10**;
   A10 `After check`, B10 **0**; A11 `Reason`, B11
   `Inventory opening balance miskeyed; restored from opening statement`;
   A12 `Source`, B12 `Opening statement, 31 Dec 2025`.
   These are fixed evidence entries, not links. The starter leaves this log blank
   so you can record your own observations; the live check remains at B3.
5. Save the reviewed copy separately. To repeat, reopen a fresh copy of the starter
   rather than erase your evidence. A zero check alone cannot prove every input
   is correct: offsetting errors can cancel.

## Check your understanding

You can show both that the baseline reconciles and how you found a bad input.

## Next lesson

Next, turn operational volume and price into forecast revenue.

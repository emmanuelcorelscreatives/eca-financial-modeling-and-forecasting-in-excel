# One-driver cash sensitivity: starter and native table solution

Use the [starter](cash-sensitivity-starter.xlsx) to perform the original Excel
lesson and compare with the [solution](cash-sensitivity-solution.xlsx). This is
an independent one-year cash example in **whole USD**, not the two-year model
or another lesson's USD-thousands scenario. Save separate local working copies.

The solution contains genuine OOXML `dataTable` definitions, not just ordinary
formulas or static values masquerading as Excel What-If tables. Their cached
numbers were computed independently. These native definitions were structurally
verified, but **not recalculated in desktop Excel**. Confirm Automatic calculation
and actual Excel behavior before relying on changed inputs or saved grids.

## Rebuild and verify in desktop Excel

1. Original inputs: cash100,000; units20,000; price50; sharecollected90%;
   payments900,000. Base closingcash is100,000.
2. Select D2:E5. Data → What-If Analysis → Data Table: leave row input blank;
   column input must be B4 (price). Add change formulas F3=E3-$B$8 and fill down.
3. Select G2:H5. Same dialog: row input blank, column input B5 (sharecollected).
   Add I3=H3-$B$8 and fill down. Do not assign the trial range as the input cell.
4. At the original inputs, check these outputs and base-row equality.

| Price | Ending cash | Change vs base |
|---:|---:|---:|
| 45 | 10,000 | -90,000 |
| 50 | 100,000 | 0 |
| 55 | 190,000 | 90,000 |

| Share collected | Ending cash | Change vs base |
|---:|---:|---:|
| 80% | 0 | -100,000 |
| 90% | 100,000 | 0 |
| 100% | 200,000 | 100,000 |

Record your actual observations, then restore price50/share90%before saving.
A nonzero change in a middle row after changing live inputs is not inherently an
error: trial values remain fixed while the live comparison base has changed.
Each table varies one input, holding the other live inputs constant. Do not add
separate sensitivity changes to estimate a simultaneous change without checking
the interaction: price55/share80%gives80,000, not90,000.

The simple formula includes only this year's sales collection share and fixed
cash payments. It is not a full receivables model, opening-AR collection schedule,
liquidity forecast or achievable-sales assessment. Period-end cash0does not prove
cash stayed nonnegative throughout the year.

Verification covered exact Decimal results, twelve cash/change cells, input-cell
identity, native table ranges and flags, an incorrect-input mutation and workbook
readback. No desktop Excel UI, native table recalculation, or real finance review
was performed. If Excel reports repair or a table does not update, retain that
observation and rebuild from the starter using the explicit dialog steps.

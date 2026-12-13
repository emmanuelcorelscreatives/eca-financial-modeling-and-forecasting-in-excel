# Scenario-routing challenge: actual starter and solution

Download the [starter](scenario-challenge-starter.xlsx) and save a separate local
copy. It contains the original specification's deliberately wrong Downside
revenue formula in Assumptions!B6. Do not repair it before observing the fault.
The [solution](scenario-challenge-solution.xlsx) contains the corrected formula
and clearly worked example comparison rows, not evidence from your own Excel run.
No external links, macros or live data sources are needed.

This is the lesson37 compact one-period case with no working-capital movement,
borrowing/repayment or tax. It is **not** the separate two-year2027/2028 integrated
forecast used in lesson36, and must not be used as its replacement. Lesson36
now supplies its own complete new synthetic practice model.

## Run the exercise in desktop Excel

1. Confirm Automatic calculation, start with Base in Scenarios!B2, then select
   Upside and Downside. Compare the selected revenue in Review!B4 with the
   independent source revenue in B14. Do not judge routing from a balanced BS.
2. In the starter's blank review rows19–21, record actual values using Paste
   Values from the live view after each selection. Enter expected revenue from
   Scenarios independently. Keep the original/replacement formulas as text;
   both are preserved in Review!B24:B25.
3. Repair only Assumptions!B6 using the formula in the original specification
   (also the solution's B6). Reselect Downside and record the fresh result in
   row22. Do not overwrite your original faulty result. Restore Base and save.

| State | Expected revenue | Selected revenue | Costs | Profit | Ending cash |
|---|---:|---:|---:|---:|---:|
| Base before | 300 | 300 | 240 | 46 | 136 |
| Upside before | 345 | 345 | 264 | 67 | 157 |
| Downside before | 240 | **300** | 228 | 58 | 148 |
| Downside after | 240 | 240 | 228 | -2 | 88 |

All four arithmetic checks equal0 in all four states. The additional Routing
status is REVIEW only for the faulty Downside state. It is not a replacement
for examining all assumptions; it cross-checks this exercise's revenue link.
The arithmetic status additionally requires all four numeric checks present,
so deleting a linked check cannot turn an incomplete test into PASS.

The case values were evaluated using HyperFormula3.1.0;44expected scenario
outputs and a blank-check negative passed. Both actual XLSX files were read
back with openpyxl for formulas, cached values, dropdown validation and formula
history stored as text. Desktop Excel recalculation/dropdown behavior was not
executed. Verify your actual results in Excel, especially after pasting or
editing formulas. Example solution rows are teaching answers, not live financial
observations or proof the broader course is ready.

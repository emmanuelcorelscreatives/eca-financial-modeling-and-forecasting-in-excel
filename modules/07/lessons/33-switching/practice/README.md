# Scenario selector: actual Excel practice workbook

Open [scenario-selector.xlsx](scenario-selector.xlsx) in desktop Excel for
Microsoft365, save a separate practice copy and enable Automatic calculation.
No external data, macros or credentials are needed. It implements the original
two-sheet lesson layout; Forecast contains **input links only**, not a complete
forecast or a reconciled statement model.

Use Assumptions!F3 to select Base, Upside and Downside. Compare both F7:F9 and
Forecast!C7:C9 with the independent scenario columns:

| Case | Revenue growth | Collection days | Cost inflation |
|---|---:|---:|---:|
| Base | 5% | 45 | 4% |
| Upside | 9% | 35 | 3% |
| Downside | -3% | 65 | 7% |

Changing only F3 must leave all selected-value and forecast-link formulas
unchanged. F8 is a day count; do not format or treat45as45%. The dropdown uses
the named choices in B4:D4 and a Stop alert, but pasting can bypass data
validation. The XLOOKUP not-found text is `Check selection`; do not convert it
to a numeric zero or treat it as a valid forecast input. Check every selected
value before downstream calculations. Restore Base and save your own result.

The actual formulas were evaluated with HyperFormula3.1.0 for all three choices
and an invalid choice:24values plus24unchanged-formula assertions. XLSX readback
verified cached Base values, formulas and the dropdown source. XLOOKUP is stored
using Excel's future-function/dynamic-array representation; use a supported
Excel version rather than manually deleting its internal function prefix.
The cached cells are not proof of recalculation on your machine. Desktop Excel
UI and validation behavior were not executed in this verification.

These5%/9%/−3% assumptions belong only to lesson33. They are not lesson36's
10%/15%/0% volume-growth assumptions, lesson37's revenue amounts, or the quarterly
capstone assumptions. Do not combine these fixtures as one financial model.

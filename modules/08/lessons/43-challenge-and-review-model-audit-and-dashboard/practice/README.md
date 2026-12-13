# Lesson 43 — find the missing forecast months

Use the [starter](minimum-cash-starter.xlsx), the [worked solution](minimum-cash-solution.xlsx)
and the preserved [review worksheet](../resources/01-Seeded-Formula-Fault-Review-Worksheet.txt).
Save separate working copies. The starter deliberately contains one logical
range fault. The solution changes only the dashboard's F8 formula; it does not
change the monthly forecast, assumptions, audit expectation or chart range.
Keep the starter unchanged while tracing the issue.

## What is supplied, and what is synthetic?

This is a **new synthetic workbook** on the saved lesson's **Jan–Dec 2027 G:R**
layout, in **whole USD**. The source narration and worksheet supply exact
formulas and key outputs, not the complete monthly inputs or finished Excel
file. The companion reproduces those verified anchors: Base, January–August
minimum 35,000; September −40,000; October −15,000; November +20,000; 45-day
collections, 30-day supplier payments, planned capex, no new borrowing. All
unprovided values, including other monthly balances and opening inputs, are
new fictional assumptions, not recovered data. This is not lesson 42's separate
F:M eight-month case or a substitute for a later adverse-scenario model.

See [source and scene correspondence](SOURCE-AND-SCENES.md) for the sources,
synthetic input conventions, traceable addresses and all twelve expected balances.
The Expected sheet contains independently calculated teaching answers, not
anything to paste over formulas or to label as your actual observations.

## Walkthrough

1. Confirm Base, Jan–Dec 2027, whole USD, and Automatic calculation in your
   authorized Excel practice environment. Preserve both original formula and
   observed values before editing. Native Office execution was not performed
   for this companion.
2. In `09_Dashboard!F8`, expect **35,000** and `F9` **Positive cash**, even
   though the chart uses the full year and includes negative September/October.
3. In `10_Audit` row 12, `C12` reads Dashboard!F8, `D12` independently uses the
   full-year cash range, `E12` is **75,000**, `F12` is zero tolerance and `G12`
   is **FAIL**. Status `B5` is FAIL; the twelve source-period checks remain PASS.
4. Trace to `07_Cash Flow!G32:R32`: G:N is January–August and O:R is
   September–December. Compare the full range with the formula in F8 and the
   chart range. Preserve the audit expectation `D12` unchanged.
5. In your working copy, edit only `09_Dashboard!F8` from
   `=MIN('07_Cash Flow'!G32:N32)` to `=MIN('07_Cash Flow'!G32:R32)`.
   Both are valid formulas; only the latter answers the full-year question.
6. Expect **−40,000 / Funding gap**, `C12=D12=−40000`, `E12=0`, row and
   overall audit PASS, supplemental numeric readiness PASS. Compare the full
   monthly chart source and all statement checks before/after. Their values
   did not change. Record actual observed results in Review Record or the
   original worksheet; the observed fields are blank deliberately.

Under the Base assumptions in this **fictional** case, month-end cash turns
negative in September, reaches −40,000 that month, remains negative in
October and becomes positive in November. This indicates a temporary modeled
pre-financing shortfall. It neither approves funding nor estimates the day cash
runs out. Arithmetic and completeness PASS do not prove liquidity.

## Negative controls in disposable copies

- Restore the truncated F8 formula: variance +75,000 and row/overall FAIL.
- Hardcode −40,000 into F8: the baseline check can pass. Increase September
  capex (`02_Inputs!O24`) from 105,000 to 110,000. The full-year expectation
  becomes −45,000; the hardcode fails. Restore the linked formula and input.
- With the repaired formula, increase December capex (`02_Inputs!R24`) from
  20,000 to 100,000. Both full-year formulas become −50,000 (December);
  related statement checks still pass. Restore.
- Clear September closing cash, substitute text, or enter `=1/0` in
  `07_Cash Flow!O32`: supplemental `10_Audit!B6` must report REVIEW. Excel MIN
  can ignore a blank or text cell in a range, so matching minima alone are not
  evidence that twelve observations exist. Restore the original source formula.
- Clear or corrupt a required cost input, mislabel December, or select an
  undocumented case: source-period status must no longer PASS. Restore.

The original-style audit `B5` reports scoped output/source checks; supplemental
`B6` requires **all twelve numeric cash values** too. Preserve failing evidence
rather than editing the expected formula or widening the allowed variance.
These fault injections are exercises, not financial actions.

Actual XLSX formulas, caches, linked chart range and independent numbers were
checked offline. Native Office recalc, chart rendering, Trace Precedents UI,
Goal Seek and What-If execution were not tested. No whole-course readiness claim.

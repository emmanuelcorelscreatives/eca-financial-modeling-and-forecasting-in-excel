# Quarterly planning capstone workbook

Open [the supplied workbook](capstone-planning-case.xlsx) in a current Excel desktop installation and save a working copy. It implements the fictional case and formula map supplied with this lesson. Amounts are **USD thousands**, forecast columns C–F are the four quarters of **2026**, and volumes are units. There are no external links or macros.

## Work through the decision

1. Keep **Inputs B2** on **Base**, set calculation to Automatic and calculate the workbook. Check opening balance **Inputs B26 = 0**. Read the scope note in Inputs B28.
2. Trace Revenue, Costs, WorkingCap and Debt into Statements. In Statements C22:F22, expect **47, 71, 101, 137** closing cash. Compare Checks C3:F4 to zero; each must reconcile.
3. Inspect **Checks row 5**, not just the PASS labels in row 8. Base cash is **3 below** the minimum of 50 at Q1 close. The arithmetic can pass while the plan fails its cash-floor objective.
4. Select **Shift** in Inputs B2. This moves capital spending from **5,5,5,5** to **2,8,5,5**. Expect closing cash **50, 71, 101, 137**; check all quarters again. Net income remains **22,28,34,40** because this simplified fixture holds depreciation and other operating assumptions fixed.
5. Record the scenario, actual calculated ranges and review in Evidence. In Decisions, state the dependency on operations approval of the timing change. Shift has **no Q1 cash cushion**. A quarter-end result says nothing about the lowest cash within that quarter.
6. Preserve the checked copy and complete Handover. Return to the intended case and record which case is saved.

## Limits and failure checks

The source blueprint specifies **zero tax**. Inputs B28 flags a nonzero or missing tax input, but it does not extend the model to calculate taxes. If a different case includes tax, build and validate its income, liability and cash-flow treatment before relying on it. Do not treat the displayed model as a tax forecast.

In a disposable copy, replace Statements C22 with 48 under Base. Checks C3 and C4 should each become 1 and arithmetic status should become REVIEW. Restore `=C21+C20` and recheck the original results. Formula changes and typed outputs must remain distinguishable from changes to supported inputs.

The example provides training practice, not evidence that a real business has this cash profile or that equipment deferral is approved. Record actual workbook observations separately from the expected numbers above. The delivered formulas were recalculated with an independent spreadsheet engine and structurally read back from XLSX; that is not an Excel desktop usability or complete business-model certification.

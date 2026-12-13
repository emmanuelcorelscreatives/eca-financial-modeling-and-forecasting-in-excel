# Diagnose interest and debt circularity

Save separate local copies of the [deliberately circular starter](circularity-starter.xlsx)
and [opening-debt solution](circularity-solution.xlsx). Open the starter with
iteration **off** and Automatic calculation in your own Excel session. Cyclic
cells intentionally have no saved output cache. Inspect the loop through
Income!C4 → Debt!C7 → Debt!C6 → CashFlow!C5 → Income!C4; exact warnings or cell
display depend on Excel. Do not enable iteration to hide the timing defect or
change global settings in a shared session.

Record the original formula before replacing only Income!C4 with `=C3*Debt!C4`.
The documented convention charges current-year interest on opening debt;
year-end draws first accrue interest next year. Verify interest4, pretax
profit8, cash before borrowing−2, borrowing7, closing debt47 and closingcash5.
A surplus variant with CashFlow!C3=3 requires no draw; restore −8 afterwards.
This does not establish that borrowing is available or that cash is adequate
within the period. Use a different model if the actual debt terms differ.

HyperFormula detected the original circular dependencies, and the corrected
results were evaluated and read back from the XLSX. Excel UI warnings and
calculation behavior were not tested. This example is a distinct one-year
illustration, not the prerequisite model for lesson36.

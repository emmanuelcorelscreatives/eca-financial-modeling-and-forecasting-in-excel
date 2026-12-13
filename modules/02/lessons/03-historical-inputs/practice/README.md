# Historical opening balances: trace and validate

Use [the starter grid](opening-reconciliation-starter.tsv) on a blank worksheet starting at **A1**. It includes only the tab-separated grid; introductory text and the footer are not worksheet rows. Use a trusted local working copy. If your import opens formula cells as text, paste the tab-separated data into Excel and verify that C20 is a formula rather than a text label. Amounts are in USD thousands. Apply formulas in column E only after inspecting the historical checks and submitted column D.

| Cell | Enter |
|---|---|
| E3 | `=C3` |
| E4 | `=C4` |
| E5 | `=C5` |
| E6 | `=C6` |
| E7 | `=SUM(E3:E6)` |
| E8 | `=C8` |
| E9 | `=C9` |
| E10 | `=C10` |
| E11 | `=SUM(E8:E10)` |
| E12 | `=E7-E11` |

Historical balance and bridge checks B12, C12, C25, C28, C30, C33, C34 and C37 should equal zero. Submitted D4 remains **48**, and D12 and D38 remain **5**. The supported ending receivables amount is **43**. After completing the validation column, E4 is **43**, E7 and E11 each show **200**, and E12 is **0**. Save your observations before concluding that the opening period reconciles. Do not infer why the submitted file was wrong or change another account to force agreement.

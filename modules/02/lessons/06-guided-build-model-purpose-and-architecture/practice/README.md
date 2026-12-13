# Lesson 6 — build the historical baseline

Use the [starter](lesson06-starter.xlsx), the [worked solution](lesson06-solution.xlsx)
and the preserved [case data and formula map](../resources/01-Fictional-case-data-and-workbook-cell-map.txt).
These are newly prepared from the exact saved fictional source, not recovered
original files or actual business history. Use whole USD, historical cutoff
September 30, 2026 and monthly October 2026–September 2027. Do not substitute
lesson 7's USD-thousands opening or the forecast assumptions of lesson 30.

## Saved scenes to cells

| Scenes | Source and exercise |
|---|---|
| 1–2 | Readme A1:B7 planning question, date and unit convention; seven saved tabs plus explicit supplemental Practice tab. |
| 3 | Source_History A1:C12 original performance table. B is trailing twelve months, C September only; never add them together. |
| 4 | Source_History A15:B33 dated opening and separate independent controls. Preserve blank row 27. Do not add controls as assets. |
| 5 | Assumptions A1:F5 original planning conventions; not forecast drivers. |
| 6–7 | Enter exact Baseline B4:B24 formulas at the listed cells only. Tie assets/liabilities and each independent control. |
| 8 | Baseline B26:B31 historical revenue/units/price and B33:B42 checks for each distinct period. |
| 9 | Baseline B44 original COUNT/SUMSQ status; not a hardcoded PASS. |
| 10 | Schedules B2 `=DATE(2026,10,1)`, C2 `=EDATE(B2,1)`, fill through M2. Outputs A1:B2 scope only; Checks B2 `=Baseline!B44`. |
| 11 | Review each original source, eighteen differences, date sequence, and blank forecast outputs; save your checked copy as `Case_Model_Stage1.xlsx`. |

The starter prepopulates original inputs, labels and period scope and leaves
48 formula exercise cells blank. Fill the exact addresses in the linked map;
leave intentional skipped rows, financial schedules and decision results blank.
The solution fills those 48 cells without changing inputs. Practice B4 counts
missing/nonnumeric values in the 37 required source cells. Practice B5 is a new
supplemental guard, REVIEW until complete; it does not replace Baseline B44.

## Expected results and checks

Assets and liabilities plus equity each **$600,000**. All 18 differences at
Baseline B16:B18, B20:B24 and B33:B42 equal zero. B44 and Checks B2 show PASS.
Twelve-month units/revenue 12,000/$1,200,000; September 1,100/$110,000;
realized price $100/unit in each. Schedules month starts run October 1, 2026
through September 1, 2027. No cash forecast or financing conclusion is built.

In a disposable completed copy, set Source_History B17 to 81,000: balance
and cash-control gaps become +1,000. Restore. Change only B29 to 79,000:
control gap +1,000 even though balances still reconcile. Restore. Set C10
to 14,399: September pretax and net-profit checks become −1 and +1.
Restore. A blank, text or error in B17 must not pass the supplemental guard.
Record actual observations separately from expected results.

The actual workbook formulas and caches were read and checked offline,
including filling the starter in memory, date sequencing and failure/restore
cases. Native Excel was not run. Use Automatic calculation in your own
approved environment; verify observed results before relying on a copy.

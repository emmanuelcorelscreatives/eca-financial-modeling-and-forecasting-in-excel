# Build the quarterly cash flow statement

1. Save a working copy of [the starter workbook](cash-flow-starter.xlsx). The workbook contains the synthetic input schedules and the exact cell positions used in the lesson. It covers the cash-flow example only, not a set of full financial statements.
2. In **Cash Flow**, enter the first-quarter formulas below. Fill each listed row across columns E–G, except row 26. In **Balance Sheet**, enter `='Cash Flow'!D27` in D5 before filling that row through G5. Keep historical opening cash in C5 unchanged.
3. Put `=D27` in **Cash Flow** E26 and fill E26 to G26 so that closing cash from one quarter supplies the next quarter’s opening balance. Do not fill the first-quarter opening-cash link through the later quarters.
4. Compare the calculated values and checks with the table below and with [the solution](cash-flow-solution.xlsx). Reconcile differences rather than typing the check values over the formulas.

| Cash Flow cell | Enter |
|---|---|
| D5 | `='Income Statement'!D24` |
| D6 | `='Capital Expenditure'!D21` |
| D8 | `='Working Capital'!C18-'Working Capital'!D18` |
| D9 | `='Working Capital'!C31-'Working Capital'!D31` |
| D10 | `='Working Capital'!D45-'Working Capital'!C45` |
| D12 | `=SUM(D5:D10)` |
| D15 | `=-'Capital Expenditure'!D18` |
| D16 | `='Capital Expenditure'!D19` |
| D17 | `=SUM(D15:D16)` |
| D20 | `='Debt Schedule'!D12` |
| D21 | `=-'Debt Schedule'!D13` |
| D23 | `=SUM(D20:D21)` |
| D25 | `=SUM(D12,D17,D23)` |
| D26 | `='Balance Sheet'!C5` |
| D27 | `=D26+D25` |
| D29 | `=D27-'Balance Sheet'!D5` |
| D30 | `=D27-D26-D25` |

| Check or measure | Q1 | Q2 | Q3 | Q4 |
|---|---:|---:|---:|---:|
| Net operating cash | 110 | 148 | 175 | 212 |
| Net investing cash | -160 | -90 | -75 | -60 |
| Net financing cash | 100 | -40 | -40 | -40 |
| Net change | 50 | 18 | 60 | 112 |
| Ending cash | 300 | 318 | 378 | 490 |
| Balance sheet cash link difference | 0 | 0 | 0 | 0 |
| Cash roll-forward difference | 0 | 0 | 0 | 0 |

The lesson supplies movements but not the starting inventory or payables levels. Their source rows use illustrative zero offsets so the supplied changes are reproducible. They are not reported opening balances. The comparison figures above are expected results for the supplied fixture; retain your actual workbook observations separately. These checks do not verify every account on a full balance sheet.

## Trace the opening balance as well as the arithmetic

A zero in row 30 only says that the entered opening cash plus movement equals closing cash. It cannot prove that the opening cash came from the right period. For Q1, trace D26 to the historical Balance Sheet C5. For Q2–Q4, inspect E26, F26 and G26 and confirm that they reference the preceding quarter’s closing cash (D27, E27 and F27). In a disposable solution copy, temporarily type 123 in E26: row 30 still reconciles even though the source chain is wrong. Restore `=D27` and verify the original expected results return. A same-formula balance-sheet link check likewise does not prove that every underlying cash-flow input is valid.

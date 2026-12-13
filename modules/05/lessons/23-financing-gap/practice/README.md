# Lesson 23 — measure the financing gap without a funding plug

Use the [starter](financing-gap-starter.xlsx), [worked solution](financing-gap-solution.xlsx)
and [original paste-ready worksheet](../resources/01-Financing-gap-practice-worksheet.txt).
These are newly prepared files from the exact saved fictional case, not recovered
original workbooks. This standalone **Q1–Q4 2027, USD thousands** cash test is
not lesson22's six-month debt schedule, lesson24's three-quarter exercise or
lesson44's new monthly whole-dollar Downside case. Do not import their assumptions.

## Setup and exact saved inputs

Save a separate working copy. Use Automatic calculation in your approved practice
environment; native Excel was not run for this companion. The starter includes
all saved inputs and labels; only the 12 specified exercise formulas are blank.
Do not populate extra loan terms, company data or fictitious funding.

| Saved cell/row | Q1 (B) | Q2 (C) | Q3 (D) | Q4 (E) |
|---|---:|---:|---:|---:|
| 5 Opening cash |60|prior closing|prior closing|prior closing|
| 6 Customer collections |140|120|160|180|
| 7 Operating cash payments |110|145|135|150|
| 8 Capital spending |20|25|40|10|
| 9 Committed debt draw |0|0|0|0|
| 10 Scheduled principal |10|10|10|10|
| 11 Scheduled interest |4|4|3|3|
| 13 Required closing cash |50|50|50|50|

Only B5 is an opening input. Row6 is cash collected, not revenue; payments
are positive source values subtracted once. The source's **pre-financing**
measure includes any already-committed draw in row9, but excludes financing
not yet agreed. In this saved case all four draws are zero. Negative balances
are left visible as an unfunded planning path, not operational bank balances.

## Saved scenes and formula tasks

| Scenes | Exact work on `Financing Gap` |
|---|---|
| 1–2 | A1:E16 starter grid, headers B4:E4, stated cash inputs/unit and four-period comparison. |
| 3 | B12 `=B5+B6+B9-SUM(B7:B8)-SUM(B10:B11)` → 56. |
| 4 | C5 `=B12` fill through E5, then fill B12 through E12. Inspect each column's own inputs and prior closing cash. |
| 5 | B14 `=MAX(0,B13-B12)` fill through E14. Gap is not cash received. |
| 6 | B16 `=MAX(B14:E14)` → 86; do not sum the four snapshots. |
| 7 | Leave C9 at zero; compare −8 cash with 50 required and 58 gap. Do not type the gap into the draw row. |
| 8–9 | Shift 30 of receipts from Q2 to Q4, inspect all outputs, restore exact original inputs. |
| 10 | Interpret the quarter-end peak under the given assumptions, not an automatic funding decision. |

The solution fills only C5:E5, B12:E12, B14:E14, B16. Practice is a new
supplemental guard for numeric population, quarter labels, movement, carry,
gap and peak (absolute tolerance 0.0000001). It does not change original
formula text or validate the factual origin of the inputs. REVIEW on the
unfinished starter is expected. Completed baseline Practice B15 should PASS.

## Worked results and controlled exercises

| Measure (USD thousands) | Q1 | Q2 | Q3 | Q4 |
|---|---:|---:|---:|---:|
| Opening cash |60|56|−8|−36|
| Pre-financing closing cash |56|−8|−36|−29|
| Gap to cash floor |0|58|86|79|
| Cash after shifting receipts Q2→Q4 |56|−38|−66|−29|
| Gap after shifting receipts |0|88|116|79|

1. Baseline peak **86 in Q3** (86,000 USD). In a working copy, change C6 to
   90 and E6 to 210, holding all other inputs fixed. Annual collections still
   total 600, but peak rises to **116 in Q3**. Restore C6=120 and E6=180; read
   every quarter, not just the peak, to verify restoration.
2. In a disposable copy omit B8 from B12: cash 76 looks plausible but the
   independent movement check flags 20 and REVIEW. Restore the exact formula.
3. Force D5 to cash floor 50: the opening-chain check flags 58 and REVIEW.
   Restore `=C12`. Likewise, a wrong-quarter gap link or summing gap snapshots
   changes the answer; restore the local quarter formula and B16 MAX.
4. Clear C9, enter text `'0`, or enter an error: REVIEW, unlike a valid numeric
   zero draw. Restore zero. A mismatched quarter label also triggers REVIEW.

Keep the committed-draw row unchanged during the saved timing exercise. The
lesson's hypothetical Q2 draw of 58 is an explanation of how an unsupported
funding entry would hide the shortfall, not a valid scenario or recommendation.
A peak is not automatically a loan amount. This quarterly test does not model
intraperiod liquidity, loan approval, interest on proposed financing or full
statements. Record observed results separately; the offline physical-XLSX
checks and these worked answers are not native Excel or cash availability evidence.

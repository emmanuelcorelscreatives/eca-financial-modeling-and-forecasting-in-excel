# Lesson 40 practice — six-month cash dashboard

[Lesson page](../README.md) · [Saved extract and worksheet recipe](../resources/01-Dashboard-practice-extract-and-worksheet-recipe.txt) · [Starter workbook](dashboard-starter.xlsx) · [Worked workbook](dashboard-solution.xlsx)

Use the dashboard to answer **when the forecast first shows a shortfall, and how large the largest modeled shortfall is**. These workbooks are a **new rendition**, not a recovered demonstration workbook. They use the exact saved fictional January–June 2027 inputs, with dollars except for units. This is a read-only reporting layer over one supplied Base extract, not an integrated forecast or a second scenario. Do not import Lesson 23’s quarterly figures, Lesson 42’s eight months, or Lesson 44’s full-year scenarios.

## Inputs and setup

Save a working copy of the starter and keep the solution for comparison. `Assumptions!B2` is `Base`; `Dashboard!B3` starts at February 28, 2027. The workbook-scoped `ReportPeriods` refers to `Model!$B$2:$G$2`, and B3’s list validation uses `=ReportPeriods`. Use the list to select an actual date, not text such as `Feb 2027`. Check that calculation is set to Automatic in your spreadsheet application. If building from scratch, create `Model`, `Assumptions` and `Dashboard`, enter these inputs, and define the name and B3 list as above.

| `Model` row | B | C | D | E | F | G |
|---|---:|---:|---:|---:|---:|---:|
| 2 Month end (date) | 2027-01-31 | 2027-02-28 | 2027-03-31 | 2027-04-30 | 2027-05-31 | 2027-06-30 |
| 3 Units | 100 | 105 | 110 | 112 | 117 | 122 |
| 4 Price per unit ($/unit) | 200 | 200 | 200 | 200 | 200 | 200 |
| 5 Revenue ($) | 20,000 | 21,000 | 22,000 | 22,400 | 23,400 | 24,400 |
| 6 Operating profit ($) | 2,000 | 2,200 | 2,400 | 2,400 | 2,700 | 2,800 |
| 7 Pre-funding cash ($) | 12,000 | 9,500 | 6,800 | 4,000 | 1,500 | −1,200 |

## Build the dashboard

Fill the 21 blank formula cells on `Dashboard`. Keep the input cells and source ranges unchanged. The supplied pair uses exact-match `INDEX/MATCH` and a scalar runway helper in place of the saved modern Excel formulas, plus one direct link per chart data cell instead of spilled formulas.

| Cell/range | Entry or build step |
|---|---|
| B2 (Scenario) | `=Assumptions!B2` — display only, not a selector. |
| B5 (Units) | `=INDEX(Model!$B$3:$G$3,1,MATCH($B$3,Model!$B$2:$G$2,0))` |
| B6:B9 | Use the same B5 pattern, changing **both endpoints of the return range** to row 4, 5, 6 and 7 respectively. The date range stays on row 2. B7 links existing revenue; do not calculate it again. |
| B10 (Cash runway) | `=IF(B9<0,"Already negative",IF(Practice!B8=0,"No shortfall through "&Practice!G4,Practice!B8-Practice!B7-1&" full months; shortfall "&INDEX(Practice!B4:G4,1,Practice!B8)))` |
| B11 (Maximum funding gap, Jan–Jun) | `=MAX(0,-MIN(Model!B7:G7))` |
| B12 (Funding flag) | `=IF(B11>0,"Funding needed in horizon","No modeled gap in horizon")` |
| K3:K8 (Month end) | Enter `=Model!B2`, then `=Model!C2` through `=Model!G2`, in order. |
| L3:L8 (Pre-funding cash) | Enter `=Model!B7`, then `=Model!C7` through `=Model!G7`, in order. |

The new `Practice` helpers are already installed. `B7` matches B3 to its month position (1–6, or 0 if unmatched). `B5:G5` returns each position only when its date is after B3 and its numeric cash is negative; otherwise that cell returns 7. `B8` takes the earliest qualifying position, or returns 0 if there is none. `B4:G4` labels the six fixed dates. For February, the selected position is 2, the first later negative is 6, and `6−2−1 = 3` counts March through May, not June. `Practice!B14` should show `PASS` once complete; it checks date anchors, numeric completeness, report-date match, key output types and Base scope. It is **not** a substitute for inspecting links and comparing the worked values. If it shows `REVIEW`, diagnose before using the dashboard.

Select `Dashboard!K2:L8` and insert a 2-D line chart beside the metrics (around C2). Use `K3:K8` as date categories and `L3:L8` as the one cash series with L2 as its name. Include zero on the vertical scale; the last point matches `L8` (−$1,200). Use month/year for B3, whole units and dollars, and a visible negative sign or parentheses. Keep the chart beside A2:B12 and leave K:L outside the management view. Check actual readability and chart appearance in your application.

## Worked results and control exercises

| B3 | Units | Price | Revenue | Operating profit | Pre-funding cash | Cash runway | Whole-horizon gap |
|---|---:|---:|---:|---:|---:|---|---:|
| Jan 2027 | 100 | $200 | $20,000 | $2,000 | $12,000 | 4 full months; shortfall Jun 2027 | $1,200 |
| Feb 2027 | 105 | $200 | $21,000 | $2,200 | $9,500 | 3 full months; shortfall Jun 2027 | $1,200 |
| Mar 2027 | 110 | $200 | $22,000 | $2,400 | $6,800 | 2 full months; shortfall Jun 2027 | $1,200 |
| Apr 2027 | 112 | $200 | $22,400 | $2,400 | $4,000 | 1 full months; shortfall Jun 2027 | $1,200 |
| May 2027 | 117 | $200 | $23,400 | $2,700 | $1,500 | 0 full months; shortfall Jun 2027 | $1,200 |
| Jun 2027 | 122 | $200 | $24,400 | $2,800 | ($1,200) | Already negative | $1,200 |

- **February to March:** change only B3. Drivers and selected cash update; the chart data, minimum (−$1,200) and gap ($1,200) do not. B12 stays `Funding needed in horizon`. Return to February for the final readout.
- **Zero is not a missing input:** in a disposable copy, replace `Model!G7` with a numeric `0`. B10 reads `No shortfall through Jun 2027`, B11 becomes $0, B12 reads `No modeled gap in horizon`, and the final chart value is zero. Clear that same cell instead: `Practice!B14` must show `REVIEW`. Restore `−1200` and check the February result again.
- The $1,200 is the deepest Jan–Jun shortfall **to zero**, not an approved draw or a cash buffer. A nonnegative month-end path does not measure within-month liquidity or what happens after June. Changing the scenario label alone does not change the supplied forecast and is out of scope.

## Saved scene correspondence and modern Excel option

| Saved scene | Where to follow it in this exercise |
|---|---|
| 1 | Use the funding question to frame the model-to-dashboard reporting view. |
| 2 | Verify `Model!A2:G7` and `Assumptions!B2` against the supplied extract. |
| 3 | `Dashboard!B2` links Base; B3 holds the February date. |
| 4 | `ReportPeriods` points to `Model!$B$2:$G$2`; B3 uses list validation. |
| 5 | B5 exact-date units lookup, February = 105. |
| 6 | B6:B9 return Model rows 4:7; verify B7 returns row 5. |
| 7 | B10 counts complete future months before the first negative cash month. |
| 8 | B10 February result is three months and June shortfall. |
| 9 | B11:B12 calculate and flag the fixed Jan–Jun maximum gap. |
| 10 | K2:L8 supplies the six-point cash chart, independent of B3. |
| 11 | Format actual dates/numbers and emphasize the gap without hiding the chart’s zero. |
| 12 | Select March; verify report-only changes and the unchanged gap. |
| 13 | Restore February and read from scenario through funding need. |

To follow the saved Excel for Microsoft 365 or Excel 2024 recipe verbatim, use the formulas below in a separate copy. For spill formulas leave `K4:K8` and `L4:L8` empty before entering the top formulas. These alternatives, chart rendering and native Excel behavior were **not run** for the supplied rendition. The distributed files were read back as XLSX and their included formulas checked with an offline formula engine; the solution chart’s source ranges and stored point values were checked, not its visual rendering.

```excel
B5: =XLOOKUP($B$3,Model!$B$2:$G$2,Model!$B$3:$G$3)
B6: =XLOOKUP($B$3,Model!$B$2:$G$2,Model!$B$4:$G$4)
B7: =XLOOKUP($B$3,Model!$B$2:$G$2,Model!$B$5:$G$5)
B8: =XLOOKUP($B$3,Model!$B$2:$G$2,Model!$B$6:$G$6)
B9: =XLOOKUP($B$3,Model!$B$2:$G$2,Model!$B$7:$G$7)
B10: =LET(k,XMATCH(B3,Model!B2:G2),hit,IFERROR(XMATCH(1,(Model!B2:G2>B3)*(Model!B7:G7<0)),0),IF(B9<0,"Already negative",IF(hit=0,"No shortfall through "&TEXT(Model!G2,"mmm yyyy"),hit-k-1&" full months; shortfall "&TEXT(INDEX(Model!B2:G2,1,hit),"mmm yyyy"))))
K3: =TRANSPOSE(Model!B2:G2)
L3: =TRANSPOSE(Model!B7:G7)
```

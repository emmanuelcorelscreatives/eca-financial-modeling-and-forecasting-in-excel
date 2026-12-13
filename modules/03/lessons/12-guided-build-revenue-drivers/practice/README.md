# Lesson 12 — exact quarterly revenue build

Use the [starter](lesson12-starter.xlsx), [worked solution](lesson12-solution.xlsx)
and preserved [revenue formula map](../resources/01-Fictional-revenue-forecast-practice-worksheet.txt).
These newly prepared files use exact saved fictional inputs, not a recovered
original workbook. The case is **2025 actual vs 2026 forecast, quarterly, USD**;
it is not the monthly lesson 18 revenue source or another lesson's unit forecast.

## Saved scene and input mapping

| Scenes | Cells / task |
|---|---|
| 1–3 | Drivers/Revenue B4:I4 eight quarter labels, Revenue J4/K4 annual headings. Historical B:E units 800/900/1000/1300, prices 50/50/52/52, recognized revenue 40000/45000/52000/67600. |
| 2, 4 | Drivers F5:I5 retained 760/840/950/1250, F6:I6 new 90/110/150/200. Fill Drivers F7:I7 `=SUM(F5:F6)` right, then Revenue B5:I5 links Drivers row7. |
| 5 | Drivers F8:I8 price 53/53/54/54. Link Revenue B6:I6 to Drivers row8. |
| 6–7 | Historical Revenue B7:E7 links recognized figures from Drivers row9. Forecast F7:I7 uses units × price; do not fill a historical link into forecast. |
| 8 | Revenue B8:I8 compares reported/calculated amount and units × price. |
| 9–10 | Revenue J/K rows5/7/8 sum their own four quarters; weighted annual price row6 is annual revenue divided by annual units, not the sum or simple average of prices. |
| 11–12 | Revenue F9:I11 compares the matching prior-year quarter; K9:K11 compares annual measures. B9:E11 intentionally blank. |
| 13 | Revenue B12:E12 divides by fixed `$J$7`; F12:I12 by fixed `$K$7`. |
| 14–15 | Inspect first/last links and separate annual from quarterly effects; save a checked copy. |

The starter contains original inputs and headers with 67 formula task cells
blank. Follow the exact fill boundaries in the map. The solution fills only
those tasks; leave historical retained/new units, forecast historical recognized
source rows, and historical comparison blanks untouched. Practice B4/B5 is a
new numeric completeness/check guard, not an original Revenue-sheet formula.

## Worked results and tests

| Metric | 2025 actual | 2026 forecast |
|---|---:|---:|
| Delivered units | 4,000 | 4,350 |
| Recognized revenue | $204,600 | $233,100 |
| Weighted realized price | $51.15 | $53.59 (displayed) |
| Q4 revenue share | 33.0% | 33.6% (displayed) |

Quarterly forecast revenue: **$45,050 / $50,350 / $59,400 / $78,300**.
All eight quarterly and two annual row8 checks are zero; annual revenue growth
is about **13.9%**. Growth and shares use one decimal place for display only.

Use disposable copies, restore after each test, and record actual observations:
- Raise Drivers F5 from 760 to 860: F5 delivered units 950, forecast F7
  $50,350 and annual K7 $238,400. Restore.
- Raise Drivers F8 from 53 to 54: forecast F7 $45,900 and annual K7 $233,950.
- Raise historical B9 to $40,100: Revenue B7 preserves the source value,
  B8 flags $100 and guarded status REVIEW. Do not replace history with a
  calculated number merely to hide the difference.
- Remove Drivers F6, set it to text or enter an error: guard REVIEW, not PASS.

Forecast row8 is a linked arithmetic check, not independent proof that the
units, price or source routing are correct. Inspect formulas and compare
source perturbations. Offline tests used actual XLSX contents and independent
quarter/year results. Native Excel was not run; use Automatic calculation in
your approved environment, and distinguish observed values from worked answers.

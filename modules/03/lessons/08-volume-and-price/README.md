# 8. Volume and price

[Course index](../../../../README.md)

## Learning objective

Calculate forecast revenue from explicitly defined volume and price drivers.

## Materials

- [Volume and Price Revenue Schedule](resources/01-Volume-and-Price-Revenue-Schedule.txt) — Paste this tab-separated schedule into cell A3 of the Revenue worksheet to recreate the lesson example with monthly assumptions, formulas, and full-year totals.
- [Volume and Price Build Check](resources/02-Volume-and-Price-Build-Check.txt) — Use this after building a revenue schedule to confirm that its drivers, formulas, and units are clear and responsive.

## Start the workbook

Open [TrailPeak_Forecast.xlsx](practice/TrailPeak_Forecast.xlsx) in Excel and save
an editable working copy. This starter contains the **Revenue** tab, headings
and line labels for January–December 2027. Its driver, unit and result cells are
blank so you can follow the lesson from its first scene. Do not use the separate
lesson 12 quarterly case as this workbook.

Follow the lesson to enter Standard Kit volumes **1,200 to 1,750** (increase by
50 each month), price **45** per unit, Premium Kit volumes **450 to 560**
(increase by 10) and price **80**. Put numeric assumptions in the cells and units
in column B; apply whole-number and currency formats as shown in the lesson.
Enter `=C4*C5` at C6, `=C8*C9` at C10 and `=C6+C10` at C12 and fill each through
column N. In O4, O6, O8, O10 and O12 sum each row’s C:N range. Leave O5 and O9
blank: monthly prices must not be summed. The preserved schedule resource above
provides the complete entry map; its tab-separated grid starts at **A3**, not A1.

Expected annual results are **17,700 Standard units / $796,500 Standard revenue**,
**6,060 Premium units / $484,800 Premium revenue**, and **$1,281,300 total revenue**.
January total is **$90,000**, February **$93,050**, December **$123,550**.
Verify formulas and actual calculated results in your workbook, not just its appearance.

After building, test one input at a time and restore before the next test:
- Change C4 from 1,200 to 1,300: C6 **58,500**, C12 **94,500**, O12 **1,285,800**;
  Premium C10 remains **36,000**. Restore C4 to 1,200.
- Change D9 from 80 to 82: D10 **37,720**, D12 **93,970**, O12 **1,282,220**;
  Standard D6 remains **56,250**. Restore D9 to 80.
- Confirm O12 is back to **1,281,300**, inspect the relative references and save.

This is the standalone monthly two-product practice case. Later customer,
seasonality and quarterly examples have their own inputs and periods; do not
silently combine their assumptions with these rows.

## Check your understanding

Revenue now has operational drivers rather than an unexplained growth figure.

## Next lesson

Next, account for how customers enter, remain, and contribute over time.

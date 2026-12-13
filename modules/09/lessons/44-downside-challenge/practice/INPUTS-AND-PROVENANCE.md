# Synthetic input specification and original-method correspondence

## Why this is NEW

The original workbook and downside specification are not included in these
materials. This is a newly authored standalone synthetic alternative for
January–December 2027, in whole USD, following the saved lesson44 method.
It is not a recovered original workbook or adverse-case specification.
None of its numeric inputs are claimed supplied-original.
No L43 monthly cash, historical balances or formula caches feed this model.
The retained original method is fixed Base vs Downside, matching periods/units,
active-input verification, monthly integrated checks, profit/cash/funding
interpretation and no output hardcodes. Original media/script remain untouched.

## Editable inputs, level versus delta

Inputs!B3 selects Base/Downside; Base source values are Cases!B5:B11 and adverse
levels Cases!C5:C11. Cases!D5:D11 is first effective month1–12. Unaffected
months always use Base levels. Downside months continue through December,
except capex which is the September event only.

| Case row / editable cell | Driver and units | Base level | Downside level | Delta description, not entry | First period |
|---|---|---:|---:|---|---|
| 5 / C5 | Multiplier × monthly Base units | 1.00 | 0.80 | −20% units, not −0.2 units | April |
| 6 / C6 | Price USD/unit | 100 | 95 | −5 USD/unit | April |
| 7 / C7 | Same-month collected fraction | 0.75 | 0.50 | −25 percentage points | April |
| 8 / C8 | Ending inventory/currentCOGS ratio | 0.50 | 0.70 | +0.20 ratio | April |
| 9 / C9 | Ending AP/current purchases fraction | 0.40 | 0.20 | −20 percentage points | April |
| 10 / C10 | Cash fixed opex USD/month | 22000 | 24000 | +2000/month including extra hiring | July |
| 11 / C11 | Paid September capex USD | 20000 | 35000 | +15000 event spending | September |

Type absolute **levels** in C, not the delta descriptions. Source spending,
costs, draws and repayments are nonnegative; cash statements subtract outflows.
All values, units, onsets and derived effects are fictional newly authored inputs.
There is no Upside case in this bounded two-case alternative; do not create one
by borrowing a different lesson's assumptions.

## Complete shared/opening data

Inputs!B5:B12 = cash30000, AR25000, inventory24000, PPE100000, AP18000,
debt40000, paid-in capital90000, retained earnings31000. Both sides179000.
B14:B18 = COGS52 USD/unit, depreciation1500 USD/month, monthly opening-debt
interest0.006, tax rate0.25 on positive pretax income, cashfloor10000.
Inputs!C22:N22 = Base units900,920,...1120; no seasonal factors or hidden driver.
Row23 = new borrowing20000 only July; row24 = repayment1000 each month;
row25 = shared paid capex78000 only July. The dataset JSON gives exact arrays.

Opening AR all settles in January; collect the selected fraction of current
revenue, carry residual one month. Opening AP all settles in January; current
AP is the selected unpaid fraction of purchases. Inventory level/currentCOGS
is a policy input; purchases=COGS+inventory change. Interest uses opening debt,
month-end draw/repay; no circular interest-on-gap logic. Taxes, opex, interest and
capex paid same-month, no tax payable/loss carryforward. Depreciation constant
is a planning simplification, not a vintage asset register. No dividends/equity
raising, other liabilities, disposals or unpaid capex. Extend all schedules
and checks together before adding those transactions.

## Source/worksheet mapping

Base and Active each contain the **same complete monthly model layout C:N**.
Base uses only Cases column B even when Inputs!B3 switches; Active selects
Cases C after its per-driver onset. Both link the same shared input schedule.
Rows3:14 operating model;16:28 working capital;30:32 PPE;34:37 debt;
39:47 cash and gaps;49:52 equity/statement totals;54:67 controls.

- Operating profit row10 = revenue−COGS−cashopex−depreciation.
- Cash row40 = collections−supplierpayments−cashopex−interest−paidtax;
  row41 independent indirect reconciliation from net income and movements.
- Row42 = openingcash+operatingcash−capex−scheduledrepayment; row43 adds
  **current new draw**. Gap row44=max(0,10000−row42).
- Row46=row43−cumulative newdraws: separately labeled diagnostic retaining
  interest/repayments, not a reoptimized financing scenario.
- All original/current Base forecast inputs remain unchanged when selecting
  Downside. Compare calculates Active−Base, same month, and first-change flags.
- Expected/independent CSV are separate **Decimal direct-model results**, not
  inputs to the live forecast. Observations is blank for actual learner evidence.

## Saved lesson44 correspondence

Scenes1–2: fixed Base, inherited horizon/planning question, preserve original.
Scenes3–4: driver/unit/sign/level-versus-change/onset and intended editable cells
are explicit above. Scenes5–6: selector-linked Active values and calculation
observation; native UI is a learner step, not executed evidence here.
Scenes7–8: period/check review and matching Base comparison. Scenes9–10:
volume/price/cost/hiring/opex/PPE effects. Scenes11–12: AR/AP/inventory and
cash movements. Scenes13–14: pre-current-draw gap, financed cash, debt/interest
and integrated balance. Scene15: conditional management conclusion with first
and largest effects. Saved visuals demand original live data; this alternative
is not a claim those original captures were reproduced or authorized for media.

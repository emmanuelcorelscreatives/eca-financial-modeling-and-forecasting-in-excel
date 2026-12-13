# Lesson 39 — one-period stress testing

[Lesson](../README.md) · [Starter XLSX](stress-starter.xlsx) · [Worked solution XLSX](stress-solution.xlsx) · [Other workbook cases](../../../../../WORKBOOK-GUIDE.md)

**Question:** do the schedules respond sensibly to no volume, volume above capacity, and no collections? Run the cases separately, not as forecasts of likely outcomes.

These are **new physical renditions of the exact saved fictional one-period example**, not recovered demonstration workbooks. The saved lesson has no separate attachment. Its 17 scenes supply the seven inputs and the baseline and three stress outcomes. The six source tabs and `Test View!A2:B17` layout are retained. Schedule addresses and formula choices below are newly authored to implement the narrated relationships; the source does not prescribe those internal schedule addresses. `Practice` is an added safeguard sheet. No original company data, calendar year, currency denomination, integrated forecast, funding terms, or capacity-expansion costs are implied. Monetary amounts use one consistent illustrative money unit; units and collection percentages are separate. Do not merge this single-period case with L23’s quarterly gap, L40’s six-month dashboard, L42’s audit, or L44’s full-year model.

## Setup and input ledger

Keep the original files unchanged. Save a copy of the starter, for example `Case_Stress_Test.xlsx`, and use the solution only for comparison. In desktop Excel, check **Formulas → Calculation Options → Automatic** (or calculate explicitly before evaluating a changed result). Record your actual application and observations; cached worked values are not evidence of your runtime recalculation.

The input cells below are populated in both files. Inputs are **levels**, not changes from Base; they apply to the same single period with no implied dates. All costs are entered as positive expenses and subtracted in profit/cash. Opening cash is a stock at the start; ending cash is a modeled closing stock, not an approved bank balance.

| Inputs cell | Label and unit | Baseline | Role |
|---|---|---:|---|
| B2 | Units (units sold/produced) | 100 | Drives current sales and variable cost; deliberately not capped. |
| B3 | Price per unit (money/unit) | 20 | Multiplies units for revenue. |
| B4 | Collection rate (fraction of current sales) | 80% (=0.8) | Current-period receipts; uncollected sales stay owed. |
| B5 | Variable cost per unit (money/unit) | 8 | Multiplies units, paid in this period. |
| B6 | Fixed cash cost (money/period) | 500 | Remains unchanged as volume changes. |
| B7 | Opening cash (money) | 1,000 | Starting cash, not additional borrowing. |
| B8 | Capacity (units/period) | 150 | Diagnostic operating limit, not an automatic sales cap. |

There are no previous receivable collections, inventory, tax, depreciation, capex, interest, debt draws or other flows in this simplified source case. Do not invent them to force a desired result. A real-model extension would require its own supported assumptions.

## Complete the starter: 30 formula cells

The starter has the inputs, labels and four additional readiness/interpretation formulas in place, but the 30 cells below are blank. Build schedules first, then link the view. The solution starts and ends at the baseline, not a stress input state.

| Sheet | Cell | Formula | Meaning |
|---|---|---|---|
| Revenue | B2 | `=Inputs!B2*Inputs!B3` | Sales earned this period. |
| Revenue | B3 | `=B2*Inputs!B4` | Cash collected from current sales. |
| Revenue | B4 | `=B2-B3` | Current sales still uncollected. |
| Costs | B2 | `=Inputs!B2*Inputs!B5` | Variable expense. |
| Costs | B3 | `=Inputs!B6` | Fixed expense, not multiplied by volume. |
| Costs | B4 | `=B2+B3` | All modeled cash payments. |
| Costs | B5 | `=Revenue!B2-B4` | Operating profit under these cost rules. |
| Cash | B2 | `=Inputs!B7` | Opening cash. |
| Cash | B3 | `=Revenue!B3` | Cash receipts, not revenue. |
| Cash | B4 | `=Costs!B4` | Cash payments. |
| Cash | B5 | `=B2+B3-B4` | Ending cash before additional action. |
| Checks | B2 | `=Revenue!B2-Revenue!B3-Revenue!B4` | Revenue bridge, should equal zero. |
| Checks | B3 | `=Cash!B5-Cash!B2-Cash!B3+Cash!B4` | Cash roll-forward, should equal zero. |
| Checks | B4 | `=Inputs!B8-Inputs!B2` | Capacity headroom; negative signals infeasibility. |

Fill `Test View!B2:B17` using these 16 links, in order. Each label is already in column A. Keep the source row aligned with its label.

| Test View cell | Formula | Label |
|---|---|---|
| B2 | `=Inputs!B2` | Units |
| B3 | `=Inputs!B3` | Price per unit |
| B4 | `=Inputs!B4` | Collection rate |
| B5 | `=Revenue!B2` | Revenue |
| B6 | `=Revenue!B4` | Uncollected sales |
| B7 | `=Costs!B2` | Variable cost |
| B8 | `=Costs!B3` | Fixed cost |
| B9 | `=Costs!B5` | Operating profit |
| B10 | `=Cash!B3` | Cash receipts |
| B11 | `=Cash!B4` | Cash payments |
| B12 | `=Cash!B5` | Ending cash |
| B13 | `=Checks!B4` | Capacity headroom, units |
| B14 | `=Checks!B2` | Revenue bridge |
| B15 | `=Checks!B3` | Cash roll-forward |
| B16 | `=Cash!B2` | Opening cash |
| B17 | `=Inputs!B8` | Capacity, units |

`Practice!B2` checks all seven inputs are numeric and nonnegative and the collection fraction does not exceed one. `B3` checks all 30 schedule/view outputs are numeric and the two bridges are within 0.000001 of zero. Missing starter outputs therefore show `REVIEW`. B4 reports capacity separately; B5 reports negative cash separately. Zero is a legitimate input, not a missing value. Input validation offers a nonnegative decimal range (collection at most one); its large finite upper bound is a practical entry guard, not a source capacity limit. Pasting can bypass validation: inspect the readiness checks and formula links too. The guard’s nonnegative input convention is limited to this exercise and is not a rule that real businesses cannot have negative opening cash.

## Exercises and exact worked results

Verify the baseline **before** changing inputs. Then follow this sequence, restoring before each separate case:

1. **No volume:** change only `Inputs!B2` from 100 to 0. Predict what disappears and what remains. Check fixed cost stays 500. Restore B2 to 100 and verify baseline.
2. **Above capacity:** change only B2 from 100 to 300; leave capacity at 150. Keep calculated results visible alongside negative headroom. Do not add a cap or overtime assumption to hide it. Restore B2 to 100 and verify baseline.
3. **No current collections:** change only B4 from 80% to 0%. Revenue and operating profit must remain unchanged; receipts drop but customer amounts owed do not disappear. Restore B4 to 80% and verify baseline.

| Test View output | Baseline | No volume | 300 units | No collections |
|---|---:|---:|---:|---:|
| Units | 100 | 0 | 300 | 100 |
| Price per unit | 20 | 20 | 20 | 20 |
| Collection rate | 80% | 80% | 80% | 0% |
| Revenue | 2,000 | 0 | 6,000 | 2,000 |
| Uncollected sales | 400 | 0 | 1,200 | 2,000 |
| Variable cost | 800 | 0 | 2,400 | 800 |
| Fixed cost | 500 | 500 | 500 | 500 |
| Operating profit | 700 | −500 | 3,100 | 700 |
| Cash receipts | 1,600 | 0 | 4,800 | 0 |
| Cash payments | 1,300 | 500 | 2,900 | 1,300 |
| Ending cash before action | 1,300 | 500 | 2,900 | −300 |
| Capacity headroom, units | 50 | 150 | −150 | 50 |
| Revenue bridge | 0 | 0 | 0 | 0 |
| Cash roll-forward | 0 | 0 | 0 | 0 |
| Opening cash | 1,000 | 1,000 | 1,000 | 1,000 |
| Capacity, units | 150 | 150 | 150 | 150 |

Independent arithmetic: at baseline `100×20 = 2000`, receipts `2000×0.8 = 1600`, uncollected `2000−1600 = 400`, and payments `100×8+500 = 1300`. Profit is `2000−1300 = 700`; ending cash is `1000+1600−1300 = 1300`. At zero volume, cash is `1000−500 = 500` and profit is `−500`. At 300 units, cash is `1000+4800−2900 = 2900`, but headroom is `150−300 = −150`. At zero collections, cash is `1000+0−1300 = −300`, a **300 shortfall before any funding or action**, while profit remains 700.

Record in your working copy: case name; input/cell; baseline and stress levels; expected result; actual observed profit, cash, headroom and bridges; changes from baseline; interpretation; and confirmation of restoration. Profit/cash changes are respectively **−1,200/−800** for no volume, **+2,400/+1,600** for 300 units, and **0/−1,600** for no collections. The source solution is a worked comparison, not a substitute for your observed results.

### Negative controls and limits

In a disposable copy, clear `Inputs!B4`: readiness must show `REVIEW`, not treat absence as a genuine 0% collection scenario. Restore numeric 0.8. In another copy change `Cash!B5` to `=B2+B3-B4+1`: the cash check must show 1 and `Practice!B3` must show `REVIEW`; restore the formula. Do not leave a faulty copy as your working baseline.

Zero bridges cannot prove correct assumptions or links. For example, wrongly tying fixed cost to units can still give zero reconciliations while making fixed cost vanish at zero volume. Compare against the 500 expected fixed cost and trace the formula. Similarly, the 300-unit case passes arithmetic checks while breaching capacity; its profit/cash is a diagnostic calculation, **not an attainable plan**. A capacity/timing/cost response would be a new assumption, not a formula repair. Positive profit is not cash availability; a negative modeled ending value is not a forecast bank balance or permission to borrow. No likelihood, staffing, supplier-term or customer-behavior conclusion follows from these simplified tests. Run the separate cases first; combined stresses require a specific additional question.

## Saved source scene correspondence

| Scene(s) | Learner action / artifact |
|---|---|
| 1–2 | Seven source inputs in `Inputs!A2:B8`; fictional one-period model and three boundary questions. |
| 3 | Save a separate stress copy and preserve baseline. |
| 4 | Verify Automatic calculation or calculate before judging changes. |
| 5 | Baseline `Test View!A2:B17`, 16 exact outputs and both bridges. |
| 6–7 | B2 → 0; no-volume worked column, fixed cost retained. |
| 8 | Separate rule-consistent response from realistic business arrangements. |
| 9–10 | Restore100, then B2 → 300; above-capacity worked column. |
| 11 | Read −150 headroom beside zero checks; no automatic capacity cap. |
| 12–13 | Restore100, then B4 → 0%; sales retained, shortfall300. |
| 14 | Contrast no sales vs no collections; do not combine prematurely. |
| 15 | Trace driver → revenue/cost → collections → cash → bridges and capacity. |
| 16 | Record separate cases, restore B2=100 and B4=80%, recheck baseline. |
| 17 | Summarize arithmetic vs feasibility and profit vs liquidity; L40 is a distinct case. |

## Verification boundary

The delivered XLSX formulas and stored values were read back from the physical files and checked with existing isolated offline calculation tools against independent arithmetic and all four saved result columns. Tests included completion of starter blanks, individual stress/restoration, capacity and collection boundaries, missing/text/error/domain controls and deliberate formula faults. **Native Excel, its UI and application recalculation were not run.** No Goal Seek, Data Table, chart, cloud model or runtime service is needed for this exercise. Verify actual recalculation in your chosen application and keep observations distinct from these worked answers.

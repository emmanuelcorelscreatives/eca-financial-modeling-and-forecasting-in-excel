# Lesson 30: integrate mapped schedules, not disconnected outputs

Open [Integrated_baseline.xlsx](Integrated_baseline.xlsx) in a separate copy.
Read the original [formula map](../resources/01-Integrated-statement-formula-map.txt)
and [completion checklist](../resources/02-Period-by-period-completion-check.txt).
This companion implements those statement formulas at their exact addresses;
forecast formulas fill from C through N. No existing course material is replaced.

## Provenance, periods and units

The original lesson 30 is a relationship map, not a complete numeric forecast.
The supplied material did not establish matching complete forecast schedules.
This workbook therefore supplies a **new synthetic forecast continuation**, not
recovered original work or the original video's completed model.

- Verified supplied opening: lesson 6's fictional parts business, **September 30,
  2026**, assets and liabilities/equity both **600,000 whole US dollars**.
  History contains its cash 80,000, AR 150,000, inventory 100,000, net PPE
  270,000, AP 100,000, debt 200,000, capital 180,000 and retained earnings 120,000.
- The same supplied reporting horizon is retained: **October 2026–September
  2027, twelve months**, C:N. This is not the annual 2027/2028 example, the
  cash-flow-only quarterly example, or lesson 31's three-month challenge.
- All **forecast inputs are new synthetic assumptions**. Opening tax payable
  zero is a newly disclosed absent-activity convention, not a recovered tax record.
- Units: volume in units, price in whole USD/unit, all financial outputs in whole
  USD (fractional dollars retained; do not round formulas to whole dollars).

## Setup and mapping

Keep History and Inputs separate from calculated schedules. Blue numbers are
inputs; black formulas remain links. Do not paste forecast results into Sources.
The [source-to-schedule map](SOURCE-MAP.md) explains every required Sources row,
opening link and input convention. Readme pins the monthly labels. Expected
contains **independent offline Decimal teaching answers**, not observations from
Excel or values to paste over formulas.

New assumptions: monthly units 1,000 increasing by 50 each month, price 100,
COGS 60% of revenue, cash opex 25,000, depreciation 3,000/month. All opening AR
settles in October; collect 60% of current sales in-month and carry 40% into the
next month. Inventory equals 75% of that month's COGS; AP equals 20% of purchases.
Opening AP and the unpaid prior-month purchases settle in the current month.
PPE purchases are 10,000 in October and March, zero otherwise; straight monthly
depreciation is a simplified planning input, not a detailed asset-register policy.
Borrow 20,000 in October and repay 10,000 every month, at month-end. Interest
uses beginning debt × 6% / 12. Raise equity 5,000 in December; distribute 2,000
in September, zero otherwise. Tax is 25% of positive pretax profit, paid that
month with no loss carryforward. Opex, interest and capex are paid in-month.
This scope has no additional balances, accrued interest, unpaid capex or other
transactions; extend schedules/statements together before introducing any.

## Expected results and actual observations

1. Save your original and a working copy. Set Excel calculation to Automatic.
   Recalculate in your own authorized environment. **Desktop Excel execution
   has not been performed for this companion.**
2. Inspect opening Balance!B9/B20 = 600,000, B21 = 0, Checks!B10 = 0.
   Trace every required Sources link, including the last forecast column.
3. October: revenue 100,000; net income 8,250; collections 210,000; supplier
   payments 104,000; operating cash 77,250; financing cash 10,000; capex −10,000;
   cash movement 77,250; closing cash **157,250**; assets **519,250**; debt 210,000.
4. September: revenue 155,000; net income 25,087.50; operating cash 24,437.50;
   financing cash −12,000; closing cash **235,950**; assets **621,700**; debt 100,000.
   Compare all twelve months with Expected, not just these endpoints.
5. For every month, Checks rows 5:10 should be zero, row 11 OK. Supplemental
   rows 13:15 and 17:20 should be zero, row 16 OK; Checks!B22 summarizes all
   twelve guarded monthly statuses. Record your actual outputs separately.

### Why two status rows?

Row 11 preserves the original map's checks and example 0.01 whole-USD tolerance.
It is not an assumption approval. Row 16 additionally tests numeric completeness,
period mapping, direct-vs-indirect cash, schedule routing, input domains, formula
errors and opening-cash continuity. Row 13 counts invalid cells at raw input
**and Sources** boundaries, so one missing value can be counted twice; any
nonzero count requires review. It is not a count of distinct missing assumptions.
The new checks are an explicit supplement, not a claim that the old map contained
them. Guarded REVIEW on an error is not permission to ignore the underlying error.

## Failure checks in disposable copies

Restore original formulas and inputs after each test. Preserve the incorrect
value/formula, first failing period and observed checks before repair.

- Clear Inputs!C8 (October borrowing): numeric completeness must fail and October
  row 16 must be REVIEW. The correct zero borrowing in other months is populated,
  not missing. Also try an error such as `=1/0` and verify REVIEW.
- Put **text** `'2000` (apostrophe prefix) in Inputs!N11. It is not a numeric
  distribution; September row 16 must be REVIEW. Restore numeric 2000.
- Change Sources!N2 to Aug 2027: period mismatch count 1, guarded REVIEW. A
  same-unit number mapped to the wrong month is still wrong.
- Change Sources!N3 to `=Revenue!M5`: the schedule routing check must fail,
  even if statement arithmetic can otherwise reconcile. Restore `=Revenue!N5`.
- Hardcode CashFlow!N22 to zero: opening-cash continuity must fail. A cash
  movement identity can be tautologically zero when both sides share a wrong link.
- Increase Inputs!N11 from 2000 to 3000: September closing cash becomes
  **234,950** and the statements still reconcile. This is a valid linked input
  change, not a formula defect. Restore the input.

Offline testing uses formulas loaded from the actual XLSX bytes, compares all
stored formula results to a formula engine, and compares all periods to the
independent direct-cash model. It is **not Excel, Goal Seek, native What-If,
financial assurance, or whole-course readiness evidence**. Period-end balances do
not establish intramonth liquidity or achievable assumptions. No balancing plug
or automatic funding decision is supplied. Lesson 42 still needs a separately
mapped eight-month audit/dashboard fixture; do not relabel this twelve-month
workbook as that different example.

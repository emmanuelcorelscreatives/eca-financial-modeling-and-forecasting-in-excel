# Lesson 44 — NEW standalone monthly Downside practice

This is an explicitly **new synthetic January–December 2027 whole-USD** case,
not the unavailable original integrated workbook, not recovered adverse lines,
and **not lesson43's synthetic Base repurposed**. It implements the saved lesson's
method with new inputs and a clearly bounded financial model. Preserve all
original course resources. Do not merge its numbers with another lesson case.

## Files and setup

- [Starter](downside-starter.xlsx): active selector starts at Base; inputs and
  both models are complete, so nothing needs inventing before the exercise.
- [Worked solution](downside-solution.xlsx): same formulas/inputs, selector
  Downside; it is an offline teaching answer, not a record of your observations.
- [Exact synthetic dataset](synthetic-dataset.json): every opening/shared input,
  monthly volume, debt draw/repayment/capex and case level/effective month.
- [Independent monthly expected results](independent-expected.csv): 24 rows
  calculated independently with decimal arithmetic, not copied from Excel.
- [Input specification, source map and provenance](INPUTS-AND-PROVENANCE.md).

Save separate original and working copies. Use Automatic calculation in your
own authorized desktop environment; do not type over formula outputs. **Native
Excel/Office, Goal Seek, What-If and chart runtime were not executed**. Offline
formula-engine tests are limited evidence. All amounts are whole USD units,
with fractional dollars retained (display two decimals); price is USD/unit.
No actual business data or investment/borrowing advice is supplied.

## Exercise

1. Keep the unchanged Base file as a reference. Inspect Inputs openings, shared
   conventions and monthly rows22:25. Check Base opening: assets179000 and
   liabilities/equity179000; no historical balancing plug is used.
2. Read Cases!B5:D11 against the input specification. C contains **new levels**,
   not additive deltas; D is first adverse month. Verify magnitude, sign, unit
   and period before using any input. A multiplier0.8 means −20% volume; it does
   not mean subtract0.8 units. Base values in B must not change.
3. Select Downside in Inputs!B3. Inspect **Active**, not only the selector:
   Jan–Mar stays Base. April units768, price95, collection fraction50%,
   inventory/COGS70%, AP/purchases20%; opex remains22000 until July24000.
   September capex is35000; July shared78000 is unchanged in both cases.
4. Compare Base and Active side by side. The fixed Base sheet always links
   Cases column B, never the active selector. Use Compare for active-minus-Base
   same-month differences. Check all24 period statuses and Compare!B22 PASS.
   Inspect arithmetic and completeness/domain checks separately from cash gaps.
5. Follow revenue → operating profit, working-capital movements → operating cash,
   paid capex → investing cash, planned debt → ending cash. Locate first effect,
   largest output difference, and first/largest floor gap. Do not infer funding
   adequacy from a balanced statement.
6. Inspect Active rows42/43/44: cash **before the current month's new draw**,
   cash after planned financing and floor gap respectively. Read the cumulative
   borrowing diagnostic row46 too. Do not conflate these definitions.
7. Record actual observations in the blank Observations sheet, retain inputs,
   scenario, period, formula address, check evidence and machine/date. Compare
   with the worked solution and independent CSV. Restore Base after temporary
   scenario checks; keep a separately labeled Downside working copy if desired.

## Exact worked expectations

| Metric | Fixed Base | Active Downside |
|---|---:|---:|
| Annual operating profit (sum monthly) | 299760.00 | 160464.00 |
| April operating profit | 22580.00 | 9524.00 |
| April operating cash | 17664.50 | −19088.46 |
| July pre-current-draw cash | 73283.50 | 2127.98 |
| July after planned20000 draw | 93283.50 | 22127.98 |
| July gap to10000 floor, before draw | 0 | 7872.02 |
| September closing cash (no new draw that month) | 112953.00 | 1233.48 |
| September pre-draw floor gap | 0 | 8766.52 |
| September no-new-borrowing diagnostic | 92953.00 | −18766.52 |
| December closing cash | 177891.00 | 26295.48 |
| December debt | 48000.00 | 48000.00 |

First operating-profit difference is **April** (−13056); largest monthly
operating-profit difference is **December** (−17232). Annual difference −139296.
First pre-draw floor-gap difference is **July**; largest is **September8766.52**.
Base minimum financed cash is48675 (January); Downside minimum1233.48 (September).
July borrowing covers that month's floor gap, but the later September floor
breach remains. Positive cash still fails a10000 minimum-cash policy. There is
**no automatic borrowing plug** and no claim the planned loan is approved.

PreDraw row42 excludes only the **current** new draw and includes earlier draws
already carried in opening cash. Row46 strips accumulated new draws while
retaining the scheduled interest and repayment assumptions: it is a diagnostic,
**not** a fully re-solved no-loan counterfactual. Financed minus PreDraw equals
20000 only in July. Debt/interest need not change between Base and Downside
because borrowing is planned, not driven by the gap.

## Failure checks in disposable copies

- Choose Unknown as selector: Active REVIEW, fixed Base remains correctly
  calculated; do not trust a fallback Base-looking output under an invalid label.
- Clear Inputs!I23 (July draw), enter text `'20000`, or `=1/0`: corresponding
  period/overall REVIEW. Numeric zero and missing are not interchangeable.
- Put13 in Cases!D5 or1.1 in Cases!C7: period/domain REVIEW. Restore4 and0.5.
- Change Inputs!F2 (April date): date mismatch REVIEW. Do not align a value
  beside the wrong month label simply to make a chart look plausible.
- Hardcode Active!F4 to100: routing check row66 REVIEW, even if downstream
  arithmetic still balances. Restore its selector-linked formula.
- Hardcode July ending cash to zero: integration checks REVIEW.
- With valid Downside inputs set July new draw to numeric0: July pre-draw
  cash2127.98 and gap7872.02 do not change, financed cash becomes2127.98;
  arithmetic remains PASS. Restore20000. This is a funding assumption change,
  not a reporting fix, and later debt/interest may change.

Checks use absolute1e−7 tolerance without rounding calculations. They verify
implemented relationships, numeric populations, documented domains/date mapping
and selected routing—not that every possible alteration is detected. A formula
with the wrong source can coincidentally return the same value; inspect exact
references too. Results are conditional on a deliberately simple monthly case,
not native Office acceptance, intramonth liquidity or full-course readiness.

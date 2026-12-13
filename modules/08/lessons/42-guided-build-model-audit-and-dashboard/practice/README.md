# Lesson 42 — mapped eight-month audit/dashboard exercise

Open [Audit_Dashboard_8Month_Synthetic.xlsx](Audit_Dashboard_8Month_Synthetic.xlsx)
in a separate working copy. Keep the original file and
[existing build map](../resources/01-Audit-and-dashboard-build-map.txt).
The [source map](SOURCE-MAP.md) identifies every observed-source address and
[formula history](FORMULA-HISTORY.md) distinguishes historical unguarded links
from the already-corrected guarded map used here.

## Provenance and scope

The supplied lesson42 material and narration specify **eight months F:M** but
do not supply a complete matching numerical forecast or dated opening balances.
This is therefore a **separate NEW synthetic January–August 2027 fixture** in
**whole USD**. Its dates, opening balances, scenarios and schedules are newly
authored teaching inputs, not recovered original model data. It is not a renamed
lesson30 twelve-month workbook or lesson40 six-month dashboard. Do not mix their
periods, units or outputs. No whole-course readiness is asserted.

The fixture includes calculated operating, working-capital, debt, capital, cash
and balance schedules. Audit and Dashboard only read those sources, not create
another forecast. Drivers are units and USD/unit; all financial amounts are USD.
Inputs are explicit, not actual business records or financing approval:

- Opening cash 15,000; AR 8,000; inventory 5,000; net PPE 30,000;
  AP 6,000; debt 20,000; equity 32,000. Assets and liabilities/equity both 58,000.
- Base units 100 in January, rising by 5/month; unit price 200; COGS 60% of
  revenue. Cash opex 9,000/month through April, 10,000 from May (hiring cost
  already included). Monthly depreciation 500. No taxes, distributions, new
  equity or additional balances under this deliberately simplified case.
- All opening AR settles in January; collect 60% of current sales in-month.
  Remaining sales settle next month. Inventory is 50% of current COGS; AP is
  30% of purchases. Opening AP and the remaining purchases are paid in-month.
- Paid capex 15,000 in February; borrow 20,000 in March; repay 1,000/month.
  Borrowing/repayment occur month-end; interest is 0.5% of opening debt/month,
  paid in-month. Operating costs and capex are also paid in-month.
- Downside changes only volume to 70% of Base. Collection/hiring assumptions
  and all other inputs stay fixed. Change Assumptions!B6, not output cells.

## Baseline and expected results

Set calculation to Automatic and recalculate in your own authorized Excel
practice environment. **No native Office/Excel UI or recalculation runtime was
executed in producing this local evidence.** The stored numbers and Expected
sheet are offline teaching answers, not observations from your machine.

1. Trace Dashboard!F12 → Audit!F14 → 'Cash Flow'!F33 → schedules. Trace
   Dashboard!B5 → Audit!B17 → F12:M12 → Checks!F8:M10. Inspect both first and
   last period links, the underlying labels, and the actual source formulas.
2. With Base selected, expected ending cash Jan–Aug is:
   **9,800; −7,625; 10,565; 9,060; 6,960; 5,265; 3,975; 3,090**.
   Audit!B16 and Dashboard!B6 must equal **1** (one full forecast month before
   the first negative month-end). This is not a daily exhaustion date.
3. All 24 source checks and Audit!F8:M10 should be numeric zero. All eight
   Audit period statuses and B17 should be Pass; Audit!B29 should be Ready.
   These statuses mean arithmetic/input completeness, **not cash adequacy**.
4. March ending cash is 10,565 **after borrowing**, while cash before new
   financing is **−9,435**. The pre-new-financing measure includes planned
   repayments. Do not infer the underlying gap disappeared because ending cash
   became positive. The case already has a February shortfall.
5. The linked chart reads Dashboard!E17:M18 and is located below the measures.
   Its XML range/cache are checked offline; actual chart display is unverified.

## Saved stress is not the live selected scenario

Stress Tests!B6:C6 records a clearly labeled **independent offline expected**
Downside test condition and minimum ending cash **−15,285**. It is not a
completed native Excel stress observation. Audit!B25:C25 and the diagnostic
note on Dashboard refer to that saved expectation, even with live Base selected.
The saved diagnostic must not masquerade as a Base output or an automatically
rerun record. If you rerun it, preserve a separate dated observation first.

Change only Assumptions!B6 from Base to Downside. Expected live ending cash is:
**9,980; −9,296; 6,410; 2,301; −2,523; −7,062; −11,316; −15,285**.
The runway remains 1; valid reconciliations still Pass despite negative cash.
Verify live units, revenue, operating profit, cash and linked chart-source cells
follow the selector. The saved stress minimum stays −15,285. Restore Base.

## Required failure tests — disposable copies only

Record your actual values and formula text using the
[blank observation log](OBSERVATIONS.csv); the Audit review-log rows below the
headings are intentionally blank, not premarked clear. Restore after each test.

| Mutation | Required result |
|---|---|
| Clear Checks!F8, replace it with text, or `=1/0` | Audit!F8 blank, F12 Incomplete, B17 Incomplete; never Pass. Repeat rows9/10. |
| Set Checks!M10 to 1 or −1 | M12 and B17 Review (zero tolerance). Do not widen tolerance to hide the fault. |
| Clear/error/text in 'Cash Flow'!H33 | Audit!H14/H16 blank, B16 Incomplete. Guarded readiness must not be Ready. |
| Set 'Cash Flow'!F33 to numeric zero | F14 zero and F16 zero: numeric zero is populated and nonnegative. |
| Set 'Cash Flow'!F33 to −1 | F16 one and runway zero: the first forecast month is already negative. |
| In a restored copy set only 'Cash Flow'!G33 to zero | No negative ending cash remains: runway Beyond forecast, **not** Incomplete. |
| Clear a required raw input (Inputs!F20), text `'200` in Inputs!M21, or error in Inputs!F23 | Source numeric gate fails; Audit period Incomplete, guarded overall not Ready. |
| Mislabel Drivers!M3 or choose undocumented selector Unknown | Source mapping/domain gate fails; do not rely on neatly reconciled zeroes. |

Overwriting output cells is only a disposable failure test, not a repair or
business scenario. Changed output links can create Review in related balance
checks even when the directly guarded cash cell becomes blank. Review takes
priority over Incomplete in B17. Inspect every period rather than predicting
that all missing values produce the same aggregate status.

Original B17 summarizes reconciliation checks, not all cash-data completeness.
Audit!B29/Dashboard!B27 are explicit supplemental readiness flags that also
require numeric ending/pre-new-financing cash and the raw source gate. A Pass
in B17 must not override an Incomplete runway or not-Ready supplemental status.
Guarded links cannot prove a formula uses the intended source when an incorrect
formula happens to return the same number. Trace precedents and period labels.

Offline verification recalculates the **actual XLSX formula bytes**, compares
stored formula caches, all eight months against independent Decimal schedules,
and fault/restore cases. This is not native Office runtime, financial assurance,
Goal Seek, What-If execution, or proof of intramonth liquidity. Negative cash is
left visible, not balanced away with an invented loan or equity plug.

# Repair the three-month statement cash link

Use the [starter workbook](integrated-link-starter.xlsx) or paste the
[original tab-separated grid](../resources/01-Integrated-statement-link-challenge.txt)
into A1. This is the same fictional exercise in illustrative money units, not
lesson 30's integrated baseline or lesson 36's two-year forecast. It's a
reconciliation exercise, not a full set of statements.

1. Save an unchanged starter copy. In a separate working copy, use desktop
   Excel with Automatic calculation. Record actual values and formula text
   before changing anything. The Review Record tab has expected results and
   blank fields for your own observations.
2. In Month 2, trace `Integrated Review!D12`. `D11` should be 140, but `D12`
   should be 110 because `=C12` uses the previous month. Expect −30 in
   `D15`, `D17`, and `D18`. Expect **+30 in Month 3's `E17`** even though
   the Month 3 balance and cash-link gaps are zero. Its movement starts from the
   stale Month 2 balance-sheet cash.
3. Replace only `D12` with `=D11`. Do not type 140 or change the underlying
   schedules. Month 2 total assets and liabilities plus equity should both
   become 345; the last month's cash-flow ending cash remains 175.
4. Verify that `B15:E15`, `C17:E17`, and `B18:E18` are all zero. Record
   your evidence using the [original review record](../resources/02-Before-and-after-review-record.txt).
   Compare with the [worked solution](integrated-link-solution.xlsx).
5. In a disposable repaired copy, raise Month 2 profit (`D2`) from 30 to 40.
   `D11` and `D12` should become 150, Month 3 ending cash should become 185,
   and the checks should still equal zero. Restore the input. In a separate
   copy, try hardcoding 140 in `D12`: the initial checks can pass, but changing
   `D2` to 40 now reveals a −10 Month 2 cash-link gap. A zero check at one
   input is not evidence that the link is live.

The local test recalculates formulas read from both physical XLSX files and
checks the exact exercise grid, stored results, repair and perturbations.
Desktop Excel recalculation and UI were not tested. The arithmetic tests do
not certify input completeness, assumption quality, or funding adequacy.

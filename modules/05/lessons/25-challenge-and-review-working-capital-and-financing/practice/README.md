# Test the February collection link

Open the [starter](collection-timing-starter.xlsx) in desktop Excel with
Automatic calculation and save a separate copy. It starts with the original
correct 80% baseline; the deliberate bad link is introduced by you in step2.
The [solution](collection-timing-solution.xlsx) contains the repaired 60% case
and a separate **offline worked comparison**, not a fresh observation from your
own Excel session. Amounts are USD thousands; these are January–March values,
not the quarter labels of lesson24 or the two-year model of lesson36.

1. Verify baseline collections100,116,136; ending receivables20,24,28; cash35,11,17;
   rows7,12,14,17and19 allzero. Keep an unchanged source copy.
2. Replace C6 with `=C5+C3*B4`. While B4 and C4 both80%, this wrong formula
   gives the same result; record its exact text, not just the apparent pass.
3. Change **only C4** to60%. The stale C6 still returns116, row7still balances,
   and February gap still appears0, but C14returns24. Inspect the precedent.
4. Restore C6 to `=C5+C3*C4`, not a hardcoded92. Now collections92,
   receivables48, closingcash−13 and fundinggap13. March receives the delayed
   cash (collections160) and ends at17. Both periods' independent collection
   input checks and roll checks should be0.
5. Preserve the changed input, original and corrected formulas, actual observed
   cash/gap values, and both periods' individual checks. Do not overwrite the
   faulty observation with the corrected expected value.

The roll-forward check alone is tautologically satisfied by a mislinked
collection amount when ending receivables use that same amount. The independent
C14 check tests the amount against the **intended February collection input**.
Even that arithmetic does not prove the receipt assumption is achievable.
The funding gap here uses zero as its floor; it does not incorporate lesson24's
20minimumcash or create financing automatically. Period-end cash also does not
prove that no intramonth shortfall occurred.

The original48expected formula values were evaluated and both actual XLSX files
read back for formulas, cached values, and original/repaired formula history as
literal text. Desktop Excel recalculation and user edits were not executed.
Confirm them in your authorized practice environment; no real forecasts or
borrowing approvals are supplied.

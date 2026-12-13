# Working capital and planned financing: actual workbook

Open [working-capital-financing.xlsx](working-capital-financing.xlsx) in desktop
Excel, save a separate copy and use Automatic calculation. Values are **USD
thousands**, over three quarters with an opening balance column. The Prior
Outputs inputs and Stage4 formulas reproduce the original worksheet map.
No external links or macros are needed. These are fictional inputs, not prior
results of another workbook or approval to borrow money.

Expected Q1 outputs: receivables50, collections170, inventory36, purchases126,
payables25.20, supplier payments115.80, interest1.20, debt75, cash before planned
borrowing−12, funding need32, cash after the planned25draw13, remaining need7.
Q2 cash after borrowing35.34; Q3 cash50.88 and debt55. All twelve movement checks
should be approximately0 within the displayed1e-6 arithmetic tolerance.

Read the two status rows separately: Q1 arithmetic passes while its funding
status is **Funding gap**. Reconciliation does not eliminate a cash shortfall.
The forecast follows only planned borrowing; it does not automatically fund the
remaining need or pretend a facility exists. If you test Q1borrowing32 instead
of25 in a separate copy, Q1cash becomes20 and remaining need0. Current-quarter
interest remains1.20 because interest uses opening debt; next-quarter interest
becomes1.64. Record the assumption change and restore the original25afterward.
Borrowing/repayment is at quarter-end in this exercise. Period-end cash still
does not prove adequate cash throughout the quarter.

A cash-collection override should fail the receivables movement check; blanking
one of the four numeric checks should make arithmetic REVIEW. Retain failed
observations instead of overwriting them with expected answers.

All44offline formula assertions passed and actual XLSX formulas/cached values
were read back. Desktop Excel recalculation and editing were not exercised.
The12movement checks test arithmetic under the supplied scope; they do not
establish complete source records, realistic collections, supported borrowing,
or correct treatment of transactions outside this simplified no-tax case.

This three-quarter example is distinct from the monthly lesson20, two-year
lesson36 and quarterly2026capstone. It does not replace the separate
2027/2028 forecast used in lesson36. That lesson now supplies a complete new
synthetic alternative; it is not a recovered original model.

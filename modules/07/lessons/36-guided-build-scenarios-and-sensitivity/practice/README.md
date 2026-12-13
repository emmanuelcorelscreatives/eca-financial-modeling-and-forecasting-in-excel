# Complete two-year scenario practice model

[Case_Model_Scenarios.xlsx](Case_Model_Scenarios.xlsx) supplies the prerequisite
layout for lesson36: Cases, Control, Assumptions, IS, BS, CF, Checks and BreakEven,
with2027inC and2028inD. This is a **newly authored synthetic teaching model**,
not the recovered original forecast or a workbook implied by earlier monthly/
quarterly exercises. Preserve your prior reconciled source; use this separate
case only if you choose the supplied alternative, with its assumptions visible.
The lesson's instruction not to invent missing tabs in an existing model still
applies: this file is a complete new model, not disconnected replacement sheets.

## Explicit scope and opening inputs

Amounts are USD thousands except volume (thousands of units) and price/cost
(USD per unit). Opening cash30, AR20, net equipment40, AP12, debt20, equity58
reconcile90assets to90liabilities/equity. Opening volume10, price10, cost6 and
fixedcashcost20 feed the two-year schedules. AR is20%ofrevenue; AP20%ofvariable
cost; annual capex15/depreciation5/interest2. Debt is unchanged. No tax, inventory,
newfinancing, distributions or other balances are modeled. Those are synthetic
scope choices, not assumptions that may be silently carried into real forecasts.

The source case rates exactly match the saved lesson. The added volume shift
is additive percentage points and applies in each forecast year. Schedules,
statements and both years' balance/direct-cash checks are linked; no plug forces
a cash or equity result. A balanced model proves arithmetic only, not viable
sales, agreed financing or sufficient cash within a year.

## Build native Excel views, not static substitutes

Open in desktop Excel with Automatic calculation. Restore Control B3=1/B6=0
before saving. Live Base output should show2028operatingprofit23.62674 and
minimumclosingcash36.128. The corresponding Upside values are33.348665/39.392;
Downside8.376/27.2572. Check both balance and cash differences near0 using an
explicit1e-8 tolerance in these illustrative units.

Follow the original worksheet map to create native Data Tables:

1. Select Control!D11:H14, choose Data → What-If Analysis → Data Table, leave
   row input blank and use Control!B3 as column input.
2. Select Control!D18:G23; again leave row input blank but use Control!B6.
3. Keep Base/0%selected and compare the scenario Base row and zero-shift
   sensitivity row to the live outputs. If the views are stale, verify
   Automatic (not Automatic Except for Data Tables) before relying on them.

The starter result grids intentionally start blank. A separate
[solution workbook](Case_Model_Scenarios_Solution.xlsx) now supplies native
OOXML one-input Data Tables at the exact scenario and sensitivity ranges, with
27 cached outputs calculated independently using Decimal arithmetic. Its Base
case and zero-shift row agree with the live saved Base outputs; both check
columns remain visible. All other workbook ZIP parts are unchanged from the
starter. These are real table definitions, but desktop Excel recalculation was
not performed. Rebuild from the starter to test the original lesson workflow;
confirm actual recalculation in your own supported Excel version before relying
on edited-case or shift results.

The Expected tab holds **offline reference values**, not native tables or your
observed Excel results.
Do not paste those values over table formulas or claim a native view was tested
because cached output exists. Both grids' output header links and check columns
are already supplied at the exact lesson coordinates.

## Prior cash-floor calculation for this new model only

BreakEven explicitly identifies Base and a **synthetic38cash-floor target**.
Independent direct-method calculation bracketed and bisected the extra
volume-growth shift at about5.763546798percentagepoints; the minimum closing
cash is38within1e-8. A0.01percentagepoint smaller shift misses that target.
This is genuine prior computed evidence for this new fixture, **not** a recovered
business goal, Goal Seek session or approval. E31showsNo under another selected
case; do not apply the Base threshold to Upside or Downside unchanged.

154HyperFormula checks compared three scenarios and15case/shift combinations
plus the computed root with an independently written direct-cash model. A cash
binding corruption was detected. Formula/cache pairs and blank result grids were
read back from the actual XLSX. Desktop Excel/Data Table/Goal Seek runtime and
UI remain unverified. Record your actual calculations and corrections separately.

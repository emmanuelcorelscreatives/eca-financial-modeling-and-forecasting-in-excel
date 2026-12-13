# Finance practice workbook route and boundaries

These are separately identified fictional exercises, not one company workbook
that can be merged by matching sheet names. Use this map with the lesson pages
and [example-context guide](EXAMPLE-CONTEXT.md). Save original/downloaded files
and make your own working copies; keep actual test observations distinct from
worked answers and cached cells.

| Lesson | Setup and files | Case boundary |
|---|---|---|
| 3 | [Historical opening balances: trace and validate](modules/02/lessons/03-historical-inputs/practice/README.md) | Historical input cleanup; tab-separated text, not an integrated forecast. |
| 6 | [Historical baseline build](modules/02/lessons/06-guided-build-model-purpose-and-architecture/practice/README.md) | Sep2026 exact historical opening; Oct2026–Sep2027 blank monthly financial workspace; starter and solution. |
| 12 | [Quarterly revenue drivers build](modules/03/lessons/12-guided-build-revenue-drivers/practice/README.md) | Independent 2025 actual/2026 forecast whole-USD quarterly source; starter and solution. |
| 15 | [Staffing and employer benefits](modules/04/lessons/15-headcount/practice/README.md) | Exact saved Jan–Dec2027 USD, four roles/full-month starts/20%benefits; standalone starter and solution, not lesson18 case. |
| 18 | [Four-month costs and operating profit](modules/04/lessons/18-guided-build-costs-and-operating-profit/practice/README.md) | Exact saved Jan–Apr2027 B:E case; supplied revenue, new physical rendition; not quarterly lesson12/19. |
| 20 | [Cash Timing](modules/05/lessons/20-receivables-and-payables/practice/README.md) | Jan–Apr2027 service expenses/AR/AP, dollars. Separate saved example. |
| 21 | [Inventory and purchase values](modules/05/lessons/21-inventory/practice/README.md) | Jan–Jun plus July look-ahead, unspecified year; Payables row8 only. Separate saved example. |
| 22 | [Two-facility debt](modules/05/lessons/22-debt-schedule/practice/README.md) | Jan–Jun2027 month-end, opening-balance interest. Separate saved example. |
| 23 | [Quarterly financing gap](modules/05/lessons/23-financing-gap/practice/README.md) | Separate Q1–Q4 2027 USD-thousands case; no automatic borrowing or loan-term import. |
| 24 | [Working capital and planned financing: actual workbook](modules/05/lessons/24-guided-build-working-capital-and-financing/practice/README.md) | Opening + three quarters; USD thousands; planned draws and a separate minimum-cash gap. |
| 25 | [Test the February collection link](modules/05/lessons/25-challenge-and-review-working-capital-and-financing/practice/README.md) | Jan–Mar; USD thousands; independent collection-timing challenge. |
| 28 | [Build the quarterly cash flow statement](modules/06/lessons/28-cash-flow/practice/README.md) | Quarterly cash-flow-only build; not complete income/balance integration. |
| 29 | [Diagnose interest and debt circularity](modules/06/lessons/29-circularity/practice/README.md) | One annual period; illustrative consistent money unit; opening-debt interest convention. |
| 30 | [Integrated baseline with mapped schedules](modules/06/lessons/30-guided-build-integrated-statements/practice/README.md) | Verified Sep2026 opening; NEW synthetic Oct2026–Sep2027 monthly forecast, whole USD; not lesson42 eight-month case. |
| 31 | [Integrated statement cash-link repair](modules/06/lessons/31-challenge-and-review-integrated-statements/practice/README.md) | Independent three-month challenge; one stale link affects two periods' cash movement checks. |
| 33 | [Scenario selector: actual Excel practice workbook](modules/07/lessons/33-switching/practice/README.md) | Scenario input selection only; percentages and collection days, not forecast outputs. |
| 34 | [One-driver cash sensitivity](modules/07/lessons/34-sensitivity/practice/README.md) | One-year cash example; whole USD; starter and native table definitions, desktop recalculation unverified. |
| 35 | [Monthly operating-profit threshold](modules/07/lessons/35-break-even/practice/README.md) | One monthly operating-profit threshold; illustrative money units, constant contribution. |
| 36 | [Complete two-year scenario practice model](modules/07/lessons/36-guided-build-scenarios-and-sensitivity/practice/README.md) | New synthetic2027–2028 integrated forecast; USD thousands/000units/USD per unit; native What-If tables remain learner steps. |
| 37 | [Scenario-routing challenge: actual starter and solution](modules/07/lessons/37-challenge-and-review-scenarios-and-sensitivity/practice/README.md) | One-period independent scenario-routing challenge; arithmetic can pass with wrong scenario. |
| 39 | [One-period boundary stress tests](modules/08/lessons/39-stress-testing/practice/README.md) | Exact saved fictional100unit/80%collection one-period case; new starter and solution, no volume cap or automatic funding. |
| 40 | [Six-month cash dashboard](modules/08/lessons/40-dashboard/practice/README.md) | Saved Jan–Jun 2027 Base extract in dollars; new workbook rendition, linked display, runway, fixed-horizon gap and cash chart. |
| 42 | [Eight-month audit/dashboard practice](modules/08/lessons/42-guided-build-model-audit-and-dashboard/practice/README.md) | Separate NEW synthetic Jan–Aug2027 monthly whole-USD F:M fixture; guarded checks, runway and fixed offline stress expectation. |
| 43 | [Full-year minimum cash range challenge](modules/08/lessons/43-challenge-and-review-model-audit-and-dashboard/practice/README.md) | Separate synthetic Jan–Dec2027 G:R whole-USD exercise; exact omitted-month fault and saved cash anchors. |
| 44 | [NEW standalone monthly Downside practice](modules/09/lessons/44-downside-challenge/practice/README.md) | New Jan–Dec2027 whole-USD case, fixed Base/active routing, funding-floor gaps; NOT original/recovered or lesson43 Base. |
| 46–47 | [Assembled review and operator practice](modules/09/lessons/46-review-pack/practice/README.md) | Exact L45 Jan–Mar dollar option comparison, year unspecified; NEW partial rendition. Base/integrated checks/April/approvals missing, release HOLD. |
| 48 | [Quarterly planning capstone workbook](modules/09/lessons/48-guided-build-capstone-planning-decision/practice/README.md) | Independent2026 quarterly planning capstone; USD thousands; changes capex timing. |
| 49 | [Reviewer change challenge](modules/09/lessons/49-challenge-and-review-capstone-planning-decision/practice/README.md) | One-period independent case; stale cash summary and decision despite balanced statements. |

## The lesson36 prerequisite is now a complete alternative

The2027–2028model was newly authored with explicit opening balances, sources,
schedules, checks and prior synthetic cash-floor calculation. It is not a
recovered prior model or permission to create disconnected replacement tabs in
your own reconciled model. Use either your complete mapped model or the supplied
complete synthetic alternative, not a combination of unrelated period examples.
The starter's native scenario/sensitivity result grids are blank until you build
them in desktop Excel with the original lesson steps. A separate structurally
verified native-table solution is supplied for comparison, but its desktop Excel
recalculation also remains unverified.

## Verification is deliberately scoped

The companion files have formula/reference checks and physical XLSX readback
where described by each guide. This does not constitute a desktop Excel UI,
Goal Seek or native Data Table execution result. Check Automatic calculation,
actual observed outputs, input completeness, original formula history, and
period-specific checks before using a result. Deliberate circular or wrong-link
starters are not correct forecasts. Solutions and worked comparison rows are
teaching answers, not observations from your own machine.

Do not treat arithmetic PASS as demand/financing approval, evidence that every
assumption is correctly selected, a full privacy review, or intraperiod liquidity.

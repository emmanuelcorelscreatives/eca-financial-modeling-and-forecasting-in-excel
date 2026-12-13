# Lesson 15 — complete exact-source staffing and benefits practice

Open the [starter](staffing-starter.xlsx) in a separate saved working copy;
compare your completed work with the [solution](staffing-solution.xlsx).
These are **newly prepared physical renditions of the saved lesson15 case**,
not recovered original workbooks. All role names, dates, salaries, benefits rate,
owner/basis labels, pay rule and original formula addresses are captured in the
saved narration and worksheet prompts. No numeric field required synthetic
replacement. This standalone **January–December2027 USD** schedule is not the
simpler lesson18 staffing block, nor a continuation of another lesson's horizon.

## Setup and exact inputs

The Staffing sheet is the lesson's one-sheet model. Practice is an explicitly
**new supplementary guard**; it does not replace or silently alter saved formulas.
Starter inputs/labels and January header are filled. Its 155 formula task cells
are blank; fill the ranges below. Blank tasks mean incomplete, not a broken
original. The solution fills only those tasks; the inputs remain identical.

| Cell / range | Exact saved content |
|---|---|
| A5:F5 | Employer Benefits Rate; B5 **20%**; Owner/People Ops; Basis/Case planning estimate |
| A6:B6 | Pay timing / First day of start month; full month; no raises or exits in 2027 |
| A7:E7 | Role / Pay Start Date / Monthly Base Salary (USD) / Owner / Basis |
| A8:C8 | Operations lead / **2027-01-01** / **6000 USD/month** |
| A9:C9 | Sales rep / **2027-01-01** / **4800 USD/month** |
| A10:C10 | Support specialist / **2027-05-01** / **5200 USD/month** |
| A11:C11 | Analyst / **2027-09-01** / **4500 USD/month** |
| D8:E11 | Each row: People Ops / Case planning estimate |
| G4 | **2027-01-01**, real Excel numeric date, not text |

Do not divide monthly salaries by twelve. Benefits are an additional employer
expense, not a deduction from pay. Starts are first-of-month; no departures,
raises, daily proration, tax/payroll deductions or payment dates are modeled.
Expense recognition is not a cash forecast. Do not merge these rows into
lesson18's different two/three-person staffing assumptions.

## Saved scene/cell/formula correspondence

| Scene | Formula task / saved relationship |
|---|---|
| 1–2 | Jan–Dec2027 Staffing; visible pay timing rule in row6. |
| 3–4 | B5 rate and A8:E11 four role inputs above. First-of-month dates must be numeric. |
| 5 | H4 `=EDATE(G4,1)`; fill H4:R4. Format G4:R4 `mmm yyyy`. |
| 6–7 | G14 `=IF(G$4>=$B8,$C8,0)`; fill down to G17, then across G14:R17. Relative role row changes, heading row4/start columnB/salary columnC remain anchored. |
| 8 | G19 `=G14*$B$5`; fill down to G22, across G19:R22. Benefits start with the associated salary. |
| 9 | G24 `=COUNTIF($B$8:$B$11,"<="&G$4)`; G25 `=SUM(G14:G17)`; G26 `=SUM(G19:G22)`; G27 `=SUM(G25:G26)`. Fill G24:R27 by row. |
| 10 | Inspect January/May/September headcount, salary, benefits and total as worked below. |
| 11 | Change only B10 to June1; observe May/June then restore May1. |
| 12 | Retain documented input sources and expense-versus-cash limitation; save a checked copy. |

There are 11 month-header formulas, 48 salary formulas, 48 benefit formulas and
48 monthly output formulas: **155** exercise cells. Source roles are repeated
in A14:A17 and A19:A22; they do not duplicate payroll assumptions.

## Exact worked expectations

| Months | Active roles | Salary/month | Benefits/month | Total/month |
|---|---:|---:|---:|---:|
| January–April | 2 | 10800 | 2160 | **12960** |
| May–August | 3 | 16000 | 3200 | **19200** |
| September–December | 4 | 20500 | 4100 | **24600** |

Support salary J16=0 in April, K16=5200 in May. Analyst N17=0 in August,
O17=4500 in September. May adds6240 total (5200 salary+1040 benefits);
September adds5400 (4500+900). Annual staffing expense is **227040 USD**,
independently summed as4×12960+4×19200+4×24600. This is a worked expectation,
not an observation from your machine. Native Office was not executed.

In your approved Excel practice environment set Automatic calculation and record
actual outputs, formula text, dates and environment in your notes or blank
Practice rows below21. Compare both first/last months and each start boundary.
Do not copy expected answers over formulas. A completed solution's Practice B17
and G15:R15 should read PASS; starter remains REVIEW until its tasks are complete.

## Controlled tests and safeguards (disposable copies; restore each)

1. **Saved scene11 test:** change B10 from May1 to **June1,2027**. May K24
   becomes2; K16/K21 become0; K27 becomes12960. June L27 is19200. Restore May1;
   May19200 returns. Benefits and salary must move together.
2. Change B5 to25%: January benefits2700 and total13500; September total25625.
   Restore20%. At numeric0% January benefits0 and total10800, still valid.
3. Numeric zero salary C10 is a populated assumption: May count remains3 and
   total12960. A zero-paid active role is not missing; never derive role count
   from nonzero expense. Restore5200.
4. Clear C10, enter text `'5200`, or `=1/0`: guarded overall REVIEW. Salary
   formulas may return apparently plausible values elsewhere; do not ignore a
   failed population guard because totals look neat. Restore numeric5200.
5. Try midmonth May15 or a start outside2027: REVIEW, because that extends
   the saved first-of-month/within-year scope. Do not guess partial-month rules.
6. Overwrite May heading with June1: date-anchor mismatch REVIEW. Restore
   the original EDATE chain; do not shift labels independently of calculations.
7. Blank the role's owner or enter benefit rate110%: REVIEW in this bounded
   exercise. Restore documented values; that rate domain is a disclosed new
   guard, not a universal employment/legal limit.
8. In K21 mislink benefits to `=K15*$B$5` instead of `=K16*$B$5`: May benefit
   reconciliation becomes−80 and REVIEW. Preserve original/replacement formula
   and failed observation before restoring. No source assumption change repairs
   a mislinked calculated cell.

Practice guards numeric input/output populations, metadata completeness, dates,
first-of-month/within-year/rate domains, salary-to-benefit/expense reconciliations
and active-role counts. They do not certify sources/compensation suitability or
detect every coincidentally equal wrong formula. Review exact references and
perturb dates too. The two workbook files are offline tested artifacts, not
native Excel/Goal Seek/UI evidence, payroll advice or whole-course readiness.

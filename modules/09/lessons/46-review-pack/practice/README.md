# Assembled review pack — exact Lesson 45 comparison, Lesson 46 method

[Lesson 46](../README.md) · [Starter XLSX](options-review-starter.xlsx) · [Worked XLSX](options-review-solution.xlsx) · [Operator guide](../../47-handover/practice/README.md) · [Original option recipe](../../45-decision-options/resources/01-Decision-options-practice-sheet.txt) · [Original review map](../resources/01-Review-pack-worksheet-map.txt)

## What is supplied — and what is not

This is a **new partial review/handover rendition**, assembled from the saved Lesson 45 fictional installation-business comparison using Lesson 46’s layout and Lesson 47’s operator method. Its horizon is **January–March, year unspecified, dollars (not thousands)**. It is not a recovered integrated workbook. Neither Lesson 44’s synthetic full-year model nor Lesson 48’s 2026 quarterly model nor Lesson 49’s one-period reviewer change is evidence for this case.

The `Options` sheet reproduces the exact saved cell recipe. `Review Pack` contains the decision question, scope, goal, source-linked downside/preferred/alternative comparison, material drivers, validation limitations and conditional recommendation. `Handover` contains the actual editable ranges, update/recovery procedure, unresolved prerequisites and blank operator fields. `Review Record` separates worked expectations from observations. `Pack Checks` contains **new comparison-only** numeric and formula-identity controls, not invented financial statements.

The original Base case, original integrated schedules and their check results are unavailable in these materials. `Review Pack!C10:E10` therefore remain blank even in the solution; the Base row identifies the missing prerequisite. No Base numbers are inferred from Downside. Integrated balance-sheet/cash-flow outcomes, April closing cash, actual financing terms, business approvals, tested native environment and operator acceptance are not supplied. This is usable comparison practice, **not a completed release-ready integrated pack**.

## Inputs, scope and meaning

Save a working copy of the starter and preserve both supplied files. Check Automatic calculation and calculate before comparing results in your application. No external-data refresh is required. Do not type worked answers into formula cells.

| Options range | Exact input | Meaning / period |
|---|---|---|
| B1 | 20000 | Unrestricted month-end cash floor, dollars, each Jan–Mar month-end. |
| B3:D3 | January, February, March | No source year supplied; do not invent dates. |
| B4:D4 | 22000, −18000, −8000 | Downside closing-cash **levels before new response/bridge**; existing financing in the starting forecast is not removed. |
| B6:D6 | 0, 25000, 0 | Earlier-collection **change in closing cash**: $25,000 received in February instead of March; benefit unwinds by March. Not extra revenue. |
| B9:D9 | 0, 30000, 30000 | Deferral **change in closing cash**: February equipment payment moves to April; March retains the cumulative benefit. Not two $30,000 savings. |
| B12:D12 | 12000, 24000, 36000 | Contractor **cumulative closing-cash changes** from $12,000 less paid per month. Capacity and sales unchanged only as an assumption. |
| B26 | 8000 | Illustrative new bridge arriving by February; no fee, interest or repayment through March assumed. Not approved financing. |

## Starter tasks and exact formulas

Complete these **28 blank formula cells**: 19 on Options and nine on Review Pack. Inputs, source labels and pending operational fields are already present.

| Cell | Formula / fill instruction |
|---|---|
| Options B7:D7 | `=B4+B6` in B7, fill right. |
| Options B10:D10 | `=B4+B9` in B10, fill right. |
| Options B13:D13 | `=B4+B12` in B13, fill right. |
| Options B15 | `=MIN(B4:D4)` |
| Options B16 | `=MIN(B7:D7)` |
| Options B17 | `=MIN(B10:D10)` |
| Options B18 | `=MIN(B13:D13)` |
| Options B20:B23 | `=MAX(0,$B$1-B15)` in B20, fill down through B23. |
| Options B27 | `=C10+B26` |
| Options B28 | `=D10+B26` |
| Review Pack C11 / D11 | `=Options!B15` / `=Options!B20` |
| Review Pack C12 / D12 | `=Options!B17` / `=Options!B22` |
| Review Pack C13 / D13 | `=Options!B18` / `=Options!B23` |
| Review Pack E11:E13 | `=IF(C11>=Options!$B$1,"Yes","No")` in E11, fill down. |

These links are safe because Options stores **independent results for each response** at separate fixed addresses; there is no selector. In a different one-selector model, capture checked runs as values with scenario, period, source and unit. Never point every case row at the same changing dashboard output. Do not create a fictional selector here to mimic the demonstration.

After completing formulas, compare every month below, not just minimum cells. Then write `Review Pack!B6` **last**, with a proposed decision and conditions. The solution supplies worked conditional wording, not a recorded business approval.

| Case | January | February | March | Minimum / low month | Gap to $20,000 | Goal met before new bridge? |
|---|---:|---:|---:|---|---:|---|
| Downside | 22000 | −18000 | −8000 | −18000 / February | 38000 | No |
| Earlier collections | 22000 | 7000 | −8000 | −8000 / March | 28000 | No |
| Equipment deferral | 22000 | 12000 | 22000 | 12000 / February | 8000 | No |
| Contractor reduction | 34000 | 6000 | 28000 | 6000 / February | 14000 | No |

The preferred **conditional candidate for review** is equipment deferral with an $8,000 bridge, compared with contractor reduction’s $14,000 gap. This is not a ranking by March cash: contractor’s $28,000 exceeds deferral’s $22,000 in March but its February minimum is lower. Deferral plus assumed bridge gives February $20,000 and March $30,000; January stays $22,000. Do not relabel the pre-bridge comparison as meeting the goal because the bridge example exists elsewhere.

## Trace, challenge and record

1. Trace `Review Pack!C12` to `Options!B17` to B10:D10; February C10 is $12,000. Trace D12 to B22: `max(0,20000−12000)=8000`. Match scenario, January–March, pre-new-bridge definition and dollars in G12. Repeat C13/D13 to B18/B23 and February C13 ($6,000).
2. Inspect `Pack Checks!B2:B5`: numeric population, all nine option identities and two bridge identities. Its PASS means comparison completeness/ties only. Base and integrated check outcomes remain unavailable, not PASS. A wrong but internally consistent assumption can still pass.
3. In a disposable copy change bridge B26 to numeric zero: funded February/March become $12,000/$22,000; pre-bridge minimum and gap stay $12,000/$8,000. Clear B26 instead: comparison completeness must show REVIEW. Restore 8000.
4. Set deferral March delta D9 to zero in a disposable copy. Minimum becomes −$8,000 and gap $28,000: this reveals the consequence of incorrectly unwinding the April payment’s March benefit. Restore 30000. It is a changed assumption, not necessarily an arithmetic tie failure.
5. Deliberately add 1 to C10’s formula: identity difference becomes 1 and comparison guard REVIEW; restore `=C4+C9`. A wrong Review Pack C12 link to contractor minimum B18 instead gives $6,000: source trace/expected comparison must detect it even if formula identities still reconcile.
6. Enter your actual observations in `Review Record!C2:F10`, including discrepancies, date and reviewer. Expected column B is not observation. Do not copy a PASS from the offline worked solution into native application acceptance.

Expected review findings: Base/prior integrated checks missing; all three responses still miss the **pre-bridge** floor; collection benefit is temporary; deferral postpones an April obligation; contractor savings carry capacity/revenue risk; financing is uncommitted. Before adopting a plan, recover the exact integrated model and Base, route each response through its appropriate schedule separately, examine all periods/checks, model April and actual facility costs, and assign/confirm responsible persons. Do not add option headline effects together as if independently additive.

## Source correspondence and completion boundaries

- **L45 scenes1–2:** question, $20,000 floor and Options B1/B3:D4. **3–5:** three cumulative closing-cash effects and option formulas. **6–7:** full-horizon minima and gaps. **8:** trade-offs and confirmation owners/dates. **9:** B26:B28 bridge illustration. **10:** conditional deferral, February timing and April extension. **11:** integrated rerun prerequisite remains missing. **12:** qualified comparison.
- **L46 scenes1–4:** Review Pack B2:B4, A9:G13 and explicit pre-bridge measure. **5–6:** fixed independent option links, Base missing instead of fabricated capture. **7:** preferred/alternative and unchanged starting downside. **8:** A17:D21 drivers. **9:** A24:D28 separates comparison controls from unavailable original checks. **10:** two critical source traces above. **11:** A30:D33 limits. **12:** B6 written last. **13:** print area A1:G33, landscape, fit width with unconstrained height. **14:** final trace/readability review remains learner work.
- **L47 scenes1–13:** the [case-specific operator guide](../../47-handover/practice/README.md) maps every handover step to this physical file.
- **L48 all11scenes / blueprint:** distinct 2026 Q1–Q4, USD thousands, 50floor, Base/Shift capex. **L49 all14scenes / attachment:** distinct one-period currency-unit receivables30→60 stale-brief challenge. Existing files are preserved; neither supplies missing L45 Base/April/checks.

Physical formulas, caches, blank unknown fields and print-area metadata were checked offline using existing isolated tools. Native Excel recalculation, print preview, PDF export, operator review and business acceptance were **not run**. Inspect actual print preview and use extra pages if needed; stored print metadata is not evidence of readable rendered output. No PDF or native-runtime claim is supplied.

# Lesson 43 source mapping and scene correspondence

The saved lesson43 narration and [existing review worksheet](../resources/01-Seeded-Formula-Fault-Review-Worksheet.txt)
are the source for the exact fault, reported/expected addresses, specified
balances and audit conclusion. No complete numeric Jan–Dec forecast was supplied
with this lesson. This new standalone synthetic fixture preserves the source
anchors below, and does not claim to recover the filmed workbook.

| Saved scene(s) | Required evidence | Fixture correspondence |
|---|---|---|
| 1–2 | Preserve workbook, Base, Jan–Dec 2027, Automatic | Starter unchanged; Assumptions!B5; dates G:R; automatic-on-load set, native recalculation unverified |
| 3 | 35,000 and Positive cash contradicted by chart | `09_Dashboard!F8:F9`; chart G19:R20 covers all twelve months |
| 4–6 | Audit row 12 observed/expected variance FAIL; other checks PASS | `10_Audit!C12:G12`, B5; `08_Checks!G14:R14` |
| 7–8 | Follow `10_Audit!C12` to `09_Dashboard!F8`; MIN stops at N32 | Exact flawed formula in starter; Trace Precedents is a learner UI step |
| 9–10 | Full cash row G32:R32; omitted O:R; D12 full-year expectation | `07_Cash Flow!G32:R32`, `10_Audit!D12`; September/October/November figures retained |
| 11–13 | Extend endpoint only; −40,000; Funding gap, zero variance/PASS | Exact F8 replacement in solution; chart, assumptions and schedules unchanged |
| 14–15 | Rerun integration checks and preserve evidence | Monthly source reconciliations and literal Review Record formulas; separate learner observations |
| 16–19 | Revision conditional on Base/terms/capex/no new debt | Given horizon and terms, same negative cash points and November recovery; no funding recommendation |
| 20–21 | General method and transition | Exercise and failure controls in practice guide; no later adverse case implied |

## Literal history (not spreadsheet operations)

- Before, `09_Dashboard!F8`: `=MIN('07_Cash Flow'!G32:N32)` → 35,000.
- Expected throughout, `10_Audit!D12`: `=MIN('07_Cash Flow'!G32:R32)` → −40,000.
- After, `09_Dashboard!F8`: `=MIN('07_Cash Flow'!G32:R32)` → −40,000.
- Audit observed `C12`: `='09_Dashboard'!F8`; variance `E12`: `=C12-D12`.
- Before variance +75,000; after zero. Chart already covers all twelve months.
  Both workbook Review Record sheets store Before/After as **literal text**.

## Synthetic schedules (whole USD)

Opening cash 50,000; AR 150,000; inventory 25,000; net PPE 200,000; AP
50,000; equity 375,000. Both sides total 425,000. November and December 2026
sales are 100,000 each, December purchases 50,000. AR represents half November
plus all December sales; AP is December purchases. No debt or equity movements.

Monthly revenue 100,000, COGS/purchases 50,000, cash opex 20,000 except 15,000
in November, depreciation 2,000. Inventory remains 25,000. The stated 45-day
term is approximated with 50% of sales paid the next month and 50% the following
month, not daily collection modeling. The 30-day supplier term is modeled as
payment of the preceding month's purchases. Cash opex and capex are paid in
month; no taxes, interest, borrowing or distributions under this simplified case.

| Month/column | Capex USD (new synthetic) | Expected closing cash USD |
|---|---:|---:|
| Jan / G | 10,000 | 70,000 |
| Feb / H | 35,000 | 65,000 |
| Mar / I | 35,000 | 60,000 |
| Apr / J | 35,000 | 55,000 |
| May / K | 35,000 | 50,000 |
| Jun / L | 35,000 | 45,000 |
| Jul / M | 35,000 | 40,000 |
| Aug / N | 35,000 | 35,000 (supplied truncated minimum falls here in this fixture) |
| Sep / O | 105,000 | −40,000 (supplied) |
| Oct / P | 5,000 | −15,000 (supplied narration) |
| Nov / Q | 0 | 20,000 (supplied narration) |
| Dec / R | 20,000 | 30,000 |

The inputs were chosen to reproduce the supplied anchors without a cash or equity
plug. `02_Inputs` drives working capital, income and capital schedules. Direct
cash from collections less supplier payments/opex and capex drives row 32;
indirect operating cash, monthly balance and no-debt checks remain separate.
Monthly period/date, numeric-input and Base-only controls are explicit. `08_Checks`
row 8 checks that modeled new borrowing remains zero; no debt facility is modeled.
Supplemental `10_Audit!B6` adds a numeric count of the twelve cash observations.
These fixture-only checks/addresses outside the saved anchors are not claims
about the historical workbook. Date serials and chart XML are verified offline,
not rendered or recalculated in native Office.

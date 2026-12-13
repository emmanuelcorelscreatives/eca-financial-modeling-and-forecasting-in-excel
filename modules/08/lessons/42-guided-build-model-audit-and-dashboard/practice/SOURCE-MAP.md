# Eight-month F:M observed-source layout

All forecast columns F:M correspond to **Jan–Aug2027 month-end Excel dates**.
Readme!F3:M3 pins those dates; Inputs, source schedules and Checks row3 use the
same dates. Audit!F5:M5 links Checks row3, and Dashboard row5 links Audit row5.
No date/currency conversion from another lesson is performed.

| Required lesson42 address | Actual calculated source and interpretation |
|---|---|
| Checks!F8:M8 | Balance assets less liabilities/equity, gated by completeness |
| Checks!F9:M9 | Direct operating cash minus independently linked indirect operating cash |
| Checks!F10:M10 | Debt opening + borrowing − repayments − ending |
| 'Cash Flow'!F20:M20 | Opening cash + operating cash − paid capex − planned repayment: cash **before new borrowing** |
| 'Cash Flow'!F33:M33 | Row20 + explicit new borrowing, never a balance-sheet plug |
| Drivers!F7:M7 | Inputs Base units × documented scenario volume factor |
| Drivers!F8:M8 | Inputs USD price/unit |
| 'Income Statement'!F8:M8 | Units × price, calculated on source statement only |
| 'Income Statement'!F24:M24 | Revenue − COGS − cash opex − depreciation |
| Assumptions!B6 | Base or Downside selector; invalid value fails source gate |
| Assumptions!B7 | Linked current-month collection fraction, 60% |
| Assumptions!B8 | Documented incremental hiring in May; cost already in Inputs |
| 'Stress Tests'!B6:C6 | Fixed independent offline Downside condition/minimum; **not live/current observed Excel result** |

Inputs!B5:B11 hold opening balances. Inputs!B13:B17 hold collection fraction,
inventory/COGS, AP/purchases, monthly opening-debt interest rate and Downside
volume factor. Inputs!F20:M27 hold Base units, price, COGS ratio, cash opex,
depreciation, paid capex, borrowing and repayment. All are new synthetic inputs.
Working Capital calculates collections, AR, inventory, purchases, AP and supplier
payments. Capital rolls PPE; Debt rolls balances and calculates interest.
Income Statement calculates net income with a disclosed zero-tax simplification.
Balance carries equity forward by net income; no distribution or equity plug.

Checks row13 counts required numeric raw values: seven openings, five shared
drivers, eight monthly inputs. Row14 compares nine source date labels to fixed
Readme dates. Row15 validates scenario/domain constraints. Row16 is one only when
the raw source gate is complete; invalid/missing/error raw values suppress the
three reported differences to blank rather than publishing a false zero.
Audit then uses preserved guarded IFERROR/ISNUMBER source links and original
status/runway relationships. No one should replace absent inputs with zero to pass.

Audit!F27:M27 and B29 are supplemental readiness, distinct from original B17:
require Pass period checks, numeric ending/pre-financing cash and valid source
gate. Dashboard!B27 links this flag. Original rows and source layout remain.
Guarded readiness certifies only the implemented teaching scope, not assumptions
or liquidity. The source addresses are fully mapped, but external system/UI
observations remain the learner's responsibility.

Expected contains static independent Decimal teaching results for both scenarios.
Its values do not feed the live forecast, Audit or Dashboard. The chart range is
Dashboard!E17:M18; an actual linked OOXML line chart with markers is supplied.
Offline range/cache integrity is not evidence that native Office rendered it.

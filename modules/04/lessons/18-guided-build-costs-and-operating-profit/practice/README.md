# Lesson 18: exact saved four-month cost build

Open [costs-operating-profit.xlsx](costs-operating-profit.xlsx) in a saved copy.
This is a newly prepared rendition of the **exact saved lesson18 figures and
layout**, not a recovered original workbook. All numeric inputs come from its
17 narrated scenes. No forecast from another lesson has been substituted.

## Prerequisite and scope

The lesson opens an existing Revenue sheet with **January–April2027**, B:E,
real first-of-month dates, units1000/1200/1350/1500 and revenue45000/54000/
60750/67500. Those supplied forecast values are populated literally here;
this companion does not invent an upstream customer/orders model or claim the
original revenue forecast was recovered. Amounts are **dollars, not thousands**.
The source does not identify a currency code; no USD conversion is imposed.
Do not import lesson12's quarterly2025–2026 model or lesson19's single-quarter
challenge. They are different cases, not a continuous chain by matching tab names.

## Inputs and exact scene mapping

- Scene1 → Revenue!B2:E4: supplied months, units and revenue above.
- Scene2 → Inputs!B2:B14: direct cost18/unit; capacity1000units/tier; added
  tier overhead1500/month; existing staff2; pay4000/month/person; hires1;
  start **March1,2027**; rent2000/month; administration3000/month;
  equipment date **February1,2027**, amount6000; upgrade date **April1,2027**,
  amount2000. Dates are real Excel numeric dates, not text strings.
- Scenes3–5 → Headcount B2:E7: fixed assumption references, IF(month>=hiredate),
  active hires0/0/1/1, staff2/2/3/3, staffing8000/8000/12000/12000.
- Scenes6–9 → Costs B2:E12: unit-driven direct cost; extra tiers
  `=MAX(0,ROUNDUP(B3/Inputs!$B$3,0)-1)` in B6; overhead per tier, rent,
  administration and linked staffing. Copy right using relative month columns.
- Scenes10–13 → Profit B2:E13: revenue−directcost=gross profit; subtract opex
  total **once**. B12 ties displayed components to opex; B13 ties profit to
  revenue less all Costs. Both checks zero in each month.
- Scenes14–15 → Capex B2:E5: exact first-of-month date comparison against
  Inputs dates places equipment/upgrade. Capex is **not** operating expense.
- Scenes16–17 → inspect all links, save your copy, retain results for later
  use only with a documented period/units map. This companion supplies no
  cash/financing/depreciation forecast or universal later-lesson prerequisite.

Checks is an explicit **new supplement**: missing/nonnumeric input counts,
period mapping, nonnegative inputs/positive capacity, and purchase/hire dates
within the four first-of-month columns. It deliberately reports REVIEW for
unsupported midmonth dates rather than silently hiding a purchase or guessing
proration. It does not silently change the original exact-date formulas.

## Exercise and worked results

Save a separate working copy. In your authorized Excel environment choose
Automatic calculation and record actual outputs; **native Office recalculation
or UI execution was not performed for this companion**. First trace the
source references at both first and last month. Then compare:

| Output | Jan | Feb | Mar | Apr |
|---|---:|---:|---:|---:|
| Direct variable cost |18000|21600|24300|27000|
| Extra tiers |0|1|1|1|
| Operating expenses |13000|14500|18500|18500|
| Gross profit |27000|32400|36450|40500|
| Operating profit |14000|17900|17950|22000|
| Profit rows12/13 |0/0|0/0|0/0|0/0|
| Capex |0|6000|0|2000|

In disposable copies (restore after each):
1. Change January units to1001, **holding supplied revenue fixed** to isolate
   the cost-side rule: extra tier1, directcost18018, profit12482. At zero units,
   extra tiers0; this does not pretend revenue is driven by the edited units in
   this supplied-input companion.
2. Delay hire to April1: March staffing8000 and profit21950, April staffing12000.
3. Raise February equipment amount to7000: capex7000, February operatingprofit
   stays17900. Do not deduct capex in Profit.
4. Hardcode March Profit!D9 to8000: displayed expense tie4000 and guarded REVIEW.
5. Clear directcost input, enter text or an error, set capacity zero, mislabel
   February, or enter a midmonth equipment date: guarded checks must REVIEW.

Offline tests read actual XLSX formulas/cache values, independently check the
saved baseline arithmetic, test changes/failures and restore. Numeric ties do
not prove valid economics, historical recovery, complete revenue integration,
native Excel behavior or full course readiness. Keep observations separate
from these worked expectations; do not paste answers over formulas.

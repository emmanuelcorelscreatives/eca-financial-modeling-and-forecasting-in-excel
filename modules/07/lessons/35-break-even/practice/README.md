# Monthly operating-profit threshold

Open [monthly-profit-threshold.xlsx](monthly-profit-threshold.xlsx) in desktop
Excel. The original fixture keeps plan units600, unit price120, variable cost72,
fixed monthly cost24,000 and profit goal12,000. Expect profit4,800, gap−7,200,
contribution48, threshold750 whole units, and150 additional units. At750 the
profit meets12,000; at749 it is11,952. These are constant-price/cost assumptions,
not evidence of attainable sales or capacity.

The file adds explicit threshold guards: no positive volume reaches a goal
above zero-unit profit with nonpositive contribution; if zero units already
meet the goal, do not report a fictitious negative threshold or a test one unit
below zero. If the plan already exceeds the target, additional units needed is
zero. This is a demonstration for plausible fixed/variable cost assumptions,
not a pricing, operational feasibility or input approval model.

For optional Goal Seek use the separate E4 test profit, changing E1 only.
It should reach approximately750 for the original goal. Leave B5=600. Compare
the continuous result with the whole-unit check; the numerical solver does not
enforce indivisible units. Restore fixture values after testing variants.

The workbook formulas and boundary cases were evaluated offline and their
saved formula/cache pairs checked. Desktop Excel Goal Seek was **not** run.
This monthly operating-profit threshold must not be substituted for lesson36's
prior two-year cash-floor break-even evidence.

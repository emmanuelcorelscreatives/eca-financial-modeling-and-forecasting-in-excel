# Reviewer change: challenge the decision as well as the balances

Open the [starter](reviewer-change-starter.xlsx) in supported desktop Excel,
use Automatic calculation and save a separate copy. It starts with closing
receivables30, correct base schedules, a deliberately typed60summary cash and
an unchanged-plan recommendation. Preserve that base case before changing it.
The [solution](reviewer-change-solution.xlsx) has the changed receivables60,
linked summary cash and revised recommendation. It is a worked answer, not your
observed review or a new period of the lesson48capstone.

1. Confirm base operatingprofit40, ARincrease10, collections190, operatingcash30,
   cashmovement10, closingcash60, cashabovefloor20 and shortfall0.
2. Change only Assumptions!B11 to60; record the reviewer request and rationale.
   Profit stays40 but collections fall160, operatingcash0, cashmovement−20,
   cash30, cashabovefloor−10 and shortfall10. Assets/equity still210 and every
   arithmetic check still0. A PASS does not justify the old recommendation.
3. Inspect Review!B2: the hardcoded60is stale. Its added tie-out B8shows30.
   Correct B2 to `=Schedules!B14`, not a typed30. Revise the recommendation to
   pause the unchanged plan and address the10shortfall before approval.
4. Keep original/changed assumptions, formulas, actual observations, check
   results and decision wording in your review record. Original summary and
   recommendation remain below that record. Retest and name the unresolved
   action and its authorized owner; do not invent a funding approval.

These are one-period fictional units with no depreciation, tax, financing or
other balances. The review fields remain unfilled until you perform the review.
The corrected recommendation is limited to the stated cash floor, not an
investment recommendation or permission to proceed with an alternative.

36offline formula assertions verified both states, the stale summary while
arithmetic passed, repair, and rejection of an incomplete check. Actual XLSX
formula/cache pairs and literal formula history were read back. Desktop Excel
UI/recalculation and an independent person's review were not performed. Repeat
the full set of applicable checks across every forecast period in your final
project, not just this compact example.

# 37. Challenge and review: Scenarios and sensitivity

[Course index](../../../../README.md)

## Learning objective

Verify statement integrity under each scenario and diagnose a downside that fails to show its intended stress.

## Materials

- [Scenario challenge workbook specification](resources/01-Scenario-challenge-workbook-specification.txt) — Reproduce the small illustrative workbook and its deliberately misrouted Downside revenue selection.

## Downloadable exercise

- [Starter, solution and verified expected outputs](practice/README.md)

## Check your understanding

Scenario differences are visible, and the statements remain reconciled.

## Next lesson

Next, review formulas for errors that reconciliation alone may not expose.

## Review the requested scenario, not just the balance check

The seeded Downside selection deliberately pulls Base revenue. Statement integrity checks still reconcile, so they cannot detect that scenario-routing error. Retain the expected scenario revenue separately, compare it with the selected input and repair the source reference before relying on the result. For the supplied figures, Downside profit changes from 58 to -2 and closing cash from 148 to 88 after repair; these are expected fictional-case calculations, not observed live results.

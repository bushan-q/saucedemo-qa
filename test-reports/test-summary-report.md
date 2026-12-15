# Test Summary Report

## Project information
SauceDemo — https://www.saucedemo.com/

Tester: Rushan. Date: 2026-12-15. Manual QA practice project.

## Objective
Verify selected functionality and document defects.

## Scope
Authentication, catalog, selected cart behavior, DevTools and basic performance observations. Full checkout, payment, API, database, load, security and automation testing were outside the executed scope.

## Environment
macOS Tahoe 26.5.2; Apple M1; Chrome 158.0.8127.89 (tester-reported).

## Testing types
Functional, positive, negative, system, exploratory, UI and basic performance analysis. Partial smoke-style coverage; no dedicated smoke suite executed.

## Execution summary
| Status | Checklist | Test cases |
|---|---:|---:|
| Total | 20 | 5 |
| Pass | 19 | 5 |
| Fail | 0 | 0 |
| Blocked | 0 | 0 |
| Observation | 1 | 0 |

These are tester-reported results; cross-browser details are missing. Cases overlap checklist items. Exploratory results are separate: three confirmed defects; re-add checks passed for three products and were blocked for three others.

## Defects
| ID | Severity | Priority | Status |
|---|---|---|---|
| [BUG-001](../bug-reports/BUG-001.md) | Medium | High | New |
| [BUG-002](../bug-reports/BUG-002.md) | Medium | High | New |
| [BUG-003](../bug-reports/BUG-003.md) | High | High | New |

One High and two Medium severity defects; all High priority. No Critical defects identified within scope.

## Risks and limitations
Limited coverage, incomplete checkout testing, missing detailed requirements, limited environment evidence, no automation, single performance trace. Screenshots and recordings are not included.

## Conclusion and recommendation
NO-GO under an assumed commercial release scenario: cart defects may affect sales and incorrect images may reduce trust. Fix defects, retest, perform regression testing and expand coverage. SauceDemo is an intentionally defective training application; this is not an actual release decision.

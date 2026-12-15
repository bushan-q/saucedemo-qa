# SauceDemo | Manual QA Portfolio

Manual testing practice for [SauceDemo](https://www.saucedemo.com/), a demo e-commerce application with intentionally defective test profiles.

## Project overview

**Date:** December 15, 2026 · **Tester:** Rushan

**Tools:** Google Chrome, Chrome DevTools, Git, GitHub, Markdown.

**Scope:** Authentication, product catalog, selected shopping cart scenarios, browser storage and basic performance analysis.

## Results at a glance

| Deliverable | Result |
|---|---|
| Authentication checklist | 20 items: 19 reported passes, 1 observation |
| Detailed test cases | 5 reported passes (overlap with checklist) |
| Exploratory defects | 3 documented: 1 High, 2 Medium severity |
| DevTools | 5 panels explored |

## Documentation

| Document | Purpose |
|---|---|
| [Authentication checklist](checklists/authentication-checklist.md) | Coverage and expected behavior |
| [Authentication test cases](test-cases/authentication-test-cases.md) | Detailed execution records |
| [BUG-001](bug-reports/BUG-001.md) | Incorrect product images |
| [BUG-002](bug-reports/BUG-002.md) | Catalog Remove button failure |
| [BUG-003](bug-reports/BUG-003.md) | Products cannot be added to cart |
| [DevTools analysis](devtools/devtools-analysis.md) | DOM, console, network, storage and performance |
| [Test summary report](test-reports/test-summary-report.md) | Results, risks and release recommendation |

## Key findings

Cart defects in the `problem_user` profile could affect sales in a hypothetical commercial application. Incorrect product images could reduce customer trust.

## Limitations

This is a practice project, not commercial experience or an actual release assessment. Results are tester-reported. Full checkout, API, database, security and load testing were not performed. Additional browser versions and some test inputs were not recorded. Screenshot and video evidence is not included.

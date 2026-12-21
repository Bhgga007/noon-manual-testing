# Manual Testing Portfolio

Manual QA work by Mustafa Bahget, software tester working in manual, API and performance testing.

Two bodies of work: manual web testing of noon Egypt from a browser as a normal user, and a read-only API contract suite against the GitHub REST API. No load or stress testing, no scanning, no injection attempts, and no test data belonging to anyone else.

## Scope: noon Egypt, web

noon Egypt, web (https://www.noon.com/egypt-ar/): search, filters, product detail page and cart, tested in a guest session on the Arabic site.

Out of scope for this pass: sign in, checkout and payment, order tracking, and the mobile apps.

## Repository layout

| Folder | What it holds |
| --- | --- |
| [`test-plan/`](test-plan/) | One plan per application: scope, approach, environments, what was covered and what was not |
| [`test-cases/`](test-cases/) | Test cases for each application, with steps, expected results and execution status |
| [`bug-reports/`](bug-reports/) | Defects that reproduced, with severity, steps to reproduce, expected and actual result |
| [`api-testing/`](api-testing/) | The Postman collection and environment, its test cases and its bug reports |

Each folder has a short README that explains its file naming and the fields used, so a report can be read here without the original ticket tool.

## Reports

| ID | Application | Area | Type | Severity | Status | Report |
| --- | --- | --- | --- | --- | --- | --- |
| BUG-01 | noon Egypt | Search - Sorting | Bug | Medium | Open | [noon-egypt-bugs.md#BUG-01](bug-reports/noon-egypt-bugs.md#bug-01) |
| BUG-02 | noon Egypt | Search - Empty and invalid queries | Bug | High | Open | [noon-egypt-bugs.md#BUG-02](bug-reports/noon-egypt-bugs.md#bug-02) |
| BUG-03 | noon Egypt | Product detail page and cart - Discount display | Bug | Medium | Open | [noon-egypt-bugs.md#BUG-03](bug-reports/noon-egypt-bugs.md#bug-03) |
| BUG-04 | noon Egypt | Search - Price range filter | Bug | Low | Open | [noon-egypt-bugs.md#BUG-04](bug-reports/noon-egypt-bugs.md#bug-04) |
| BUG-05 | noon Egypt | Search - Facet filters | Bug | Medium | Open | [noon-egypt-bugs.md#BUG-05](bug-reports/noon-egypt-bugs.md#bug-05) |
| BUG-06 | noon Egypt | Cart - Quantity changes | Bug | Medium | Open | [noon-egypt-bugs.md#BUG-06](bug-reports/noon-egypt-bugs.md#bug-06) |
| BUG-07 | noon Egypt | Cross-page consistency - Price formatting | Bug | Low | Open | [noon-egypt-bugs.md#BUG-07](bug-reports/noon-egypt-bugs.md#bug-07) |
| BUG-08 | noon Egypt | Localization and display - Page title | Bug | Low | Open | [noon-egypt-bugs.md#BUG-08](bug-reports/noon-egypt-bugs.md#bug-08) |
| BUG-09 | noon Egypt | Product detail page - Number formatting | Bug | Low | Open | [noon-egypt-bugs.md#BUG-09](bug-reports/noon-egypt-bugs.md#bug-09) |
| BUG-10 | noon Egypt | Cart - Pricing and totals | Bug | Low | Open | [noon-egypt-bugs.md#BUG-10](bug-reports/noon-egypt-bugs.md#bug-10) |
| BUG-11 | noon Egypt | Product detail page - Variant selection | Bug | Low | Open | [noon-egypt-bugs.md#BUG-11](bug-reports/noon-egypt-bugs.md#bug-11) |

The full report set, with steps to reproduce and expected and actual results, is in [noon-egypt-bugs.md](bug-reports/noon-egypt-bugs.md) and in the [Excel workbook](bug-reports/noon-egypt-bug-reports.xlsx).

Test plan for the pass: [noon-egypt-test-plan.md](test-plan/noon-egypt-test-plan.md), with the scope, approach, environments, entry and exit criteria, and the risks that come with testing a live site.

Test cases for the same application: [noon-egypt-manual-test-cases.md](test-cases/noon-egypt-manual-test-cases.md) and the [Excel workbook](test-cases/noon-egypt-manual-test-cases.xlsx). All 74 cases are written and still to be executed, so every status reads Not Run.

## API testing: GitHub REST API

A read-only contract suite against `https://api.github.com`, built in Postman and runnable from the command line with Newman. Nothing in it writes to the API: no POST, PATCH, PUT or DELETE, no token in any file, no load testing.

- 9 folders, 40 requests, 189 assertions, every request with its own test script.
- Coverage: meta and rate limits, repositories, issues and their query parameters, pagination and the `Link` header, pull requests and commits, users, search, auth failures, and conditional requests with `ETag` and `If-None-Match`.
- 59 test cases in Given / When / Then, all Not Run, in the workbook and in Markdown.
- 6 defects recorded against the live API, each with the exact requests to re-run it.

| File | What it is |
| --- | --- |
| [`api-testing/`](api-testing/) | The folder README: what is covered, how to import it into Postman, how to run it with the runner and with Newman |
| [github-rest-api.postman_collection.json](api-testing/github-rest-api.postman_collection.json) | The collection |
| [github-rest-api.postman_environment.json](api-testing/github-rest-api.postman_environment.json) | The environment, with an empty `token` placeholder |
| [github-api-test-cases.md](api-testing/test-cases/github-api-test-cases.md) · [workbook](api-testing/test-cases/github-api-test-cases.xlsx) | The 59 test cases |
| [github-api-bugs.md](api-testing/bug-reports/github-api-bugs.md) · [workbook](api-testing/bug-reports/github-api-bug-reports.xlsx) | The 6 API defects |

| ID | Area | Type | Severity | Status | Report |
| --- | --- | --- | --- | --- | --- |
| BUG-01 | Issues - query parameter validation | Bug | Medium | Open | [github-api-bugs.md#BUG-01](api-testing/bug-reports/github-api-bugs.md#bug-01) |
| BUG-02 | Issues - pagination | Bug | Medium | Open | [github-api-bugs.md#BUG-02](api-testing/bug-reports/github-api-bugs.md#bug-02) |
| BUG-03 | Rate limits - code search | Bug | Low | Open | [github-api-bugs.md#BUG-03](api-testing/bug-reports/github-api-bugs.md#bug-03) |
| BUG-04 | Errors - documentation links | Bug | Low | Open | [github-api-bugs.md#BUG-04](api-testing/bug-reports/github-api-bugs.md#bug-04) |
| BUG-05 | Pagination - per_page clamping | Bug | Low | Open | [github-api-bugs.md#BUG-05](api-testing/bug-reports/github-api-bugs.md#bug-05) |
| BUG-06 | Issues - query parameter validation | Bug | Low | Open | [github-api-bugs.md#BUG-06](api-testing/bug-reports/github-api-bugs.md#bug-06) |

The API reports have their own table because the two sets restart their numbering, so a single table would carry two BUG-01 rows.

## How to read a report

A bug report opens with the application, environment and severity, then the preconditions and numbered steps needed to reproduce it, followed by the expected and actual result. Anything that did not reproduce on a second run is marked as such rather than dropped. The API reports follow the same shape, with the request that reproduces the defect in place of the numbered browser steps.

# Manual Testing Portfolio

Manual QA work by Mustafa Bahget, software tester working in manual, API and performance testing.

Everything in this repository was tested from a browser as a normal user on a public application. No load or stress testing, no scanning, no injection attempts, and no test data belonging to anyone else.

## Repository layout

| Folder | What it holds |
| --- | --- |
| [`test-plan/`](test-plan/) | One plan per application: scope, approach, environments, what was covered and what was not |
| [`test-cases/`](test-cases/) | Test cases for each application, with steps, expected results and execution status |
| [`bug-reports/`](bug-reports/) | Defects that reproduced, with severity, steps to reproduce, expected and actual result |

Each folder has a short README that explains its file naming and the fields used, so a report can be read here without the original ticket tool.

## Reports

| ID | Application | Area | Type | Severity | Status | Report |
| --- | --- | --- | --- | --- | --- | --- |
| _Reports are added to this table as they are written._ | | | | | | |

## How to read a report

A bug report opens with the application, environment and severity, then the preconditions and numbered steps needed to reproduce it, followed by the expected and actual result. Anything that did not reproduce on a second run is marked as such rather than dropped.

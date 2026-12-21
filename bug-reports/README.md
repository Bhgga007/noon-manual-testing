# Bug reports

One file per defect, named `BUG-<number>-<short-title>.md`, for example `BUG-001-cart-count-not-updated.md`.

Each report uses these fields:

| Field | Meaning |
| --- | --- |
| ID | `BUG-<number>` |
| Title | What is wrong, in one line |
| Application | Site or app, with the exact page URL |
| Environment | Browser and version, operating system, screen size, account or role |
| Severity | Impact on the user: Critical, Major, Minor or Cosmetic |
| Priority | How soon it should be fixed |
| Preconditions | State required before the first step |
| Steps to reproduce | Numbered steps, starting from the page where the problem is visible |
| Expected result | What should happen |
| Actual result | What happened instead |
| Reproducibility | How many times it reproduced out of how many attempts |
| Evidence | Screenshot file in this repository, or a description of the recording |
| Status | Open, Retested or Closed |

Screenshots are stored next to the report that uses them, in the same folder. A defect that did not reproduce on a second run is written up with its reproducibility stated, not dropped.

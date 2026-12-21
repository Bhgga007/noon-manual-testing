# Test cases

Test cases are grouped by application, one file per area, named `<application>-<area>.md` (for example `example-app-checkout.md`).

Every case uses the same table, so a case can be read and re-executed later without the original ticket tool:

| Field | Meaning |
| --- | --- |
| ID | `TC-<area>-<number>`, unique inside the application |
| Title | What the case checks, in one line |
| Precondition | State needed before the first step |
| Steps | Numbered actions, one per line |
| Expected result | What the application should do |
| Actual result | What it did on the run recorded |
| Status | Pass, Fail, or Blocked with the reason |

A failed case links to the bug report it produced in [`../bug-reports/`](../bug-reports/).

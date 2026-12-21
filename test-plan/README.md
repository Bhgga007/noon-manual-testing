# Test plans

One plan per application, written before testing starts and updated as coverage grows.

File naming: `<application>-test-plan.md`, for example `example-app-test-plan.md`.

Each plan covers:

- **Application and URL** - what is under test and where it runs.
- **Scope** - the flows and areas covered, listed by feature.
- **Out of scope** - areas deliberately left untested, with the reason.
- **Approach** - exploratory testing from the browser as a normal user, with test cases written for the flows that carry the most risk.
- **Environments** - browser and version, operating system, screen size, and the account or role used.
- **Entry and exit criteria** - when testing starts and what has to be true to call it finished.
- **Risks and notes** - anything that limits the result, such as a flow that needs a real payment or an account that cannot be created.

Test plans describe intention and coverage. The findings themselves live in [`../bug-reports/`](../bug-reports/).

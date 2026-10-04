# 05: Common Core Project Results

**What to build:** A Student Profile lists every finished Common Core project attempt, including failures and repeated attempts, with the newest result first.

**Blocked by:** 01: Credentialed Student Lookup.

**Status:** ready-for-agent

- [ ] Every finished Common Core attempt appears as a separate Project Result, including passed, failed, and repeated attempts.
- [ ] In-progress attempts and projects outside the Common Core are excluded.
- [ ] Project Results are ordered by completion time, newest first, across all available pages of results.
- [ ] Each Project Result displays its project name and passed or failed outcome, plus final mark and completion date when available; missing optional values are labeled rather than invented.
- [ ] A failed required project request prevents the Student Profile from opening and leaves an actionable error on the lookup view.
- [ ] App-level tests cover repeated attempts, mixed outcomes, ordering, missing optional values, and failed requests through controlled HTTP responses.

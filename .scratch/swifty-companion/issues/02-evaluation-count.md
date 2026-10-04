# 02: Evaluation Count

**What to build:** A successful Student Lookup shows the number of completed peer evaluations the Student performed. The count is required before the Student Profile opens.

**Blocked by:** 01: Credentialed Student Lookup.

**Status:** ready-for-agent

- [ ] A live check with locally supplied 42 application credentials confirms access to completed evaluations performed and a reliable total; any access denial is recorded as a blocker rather than silently substituting another value.
- [ ] A successful response with no completed evaluations displays an Evaluation Count of `0`.
- [ ] A successful response with completed evaluations displays the correct total, including when the endpoint paginates results.
- [ ] Evaluations received and correction points do not contribute to Evaluation Count.
- [ ] If the required evaluation request fails, the Student Profile does not open; the lookup view preserves the 42 Login, explains the failure, and permits retry.
- [ ] App-level tests cover positive count, confirmed zero, and request failure through controlled HTTP responses.

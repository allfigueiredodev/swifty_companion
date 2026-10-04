# 04: Common Core Skills

**What to build:** A Student Profile presents Common Core skill progress as readable bars and explains when no skills are recorded.

**Blocked by:** 01: Credentialed Student Lookup.

**Status:** ready-for-agent

- [ ] Each Common Core skill displays its name, numeric level, and percentage in a progress bar.
- [ ] Skills are ordered by descending numeric level, then name for ties.
- [ ] An empty Common Core skill set displays a clear empty state instead of a blank section.
- [ ] Skills from other cursus records are not mixed into the Common Core section.
- [ ] A failed required skills request prevents the Student Profile from opening and leaves an actionable error on the lookup view.
- [ ] App-level tests cover populated, empty, and failed-request cases through controlled HTTP responses.

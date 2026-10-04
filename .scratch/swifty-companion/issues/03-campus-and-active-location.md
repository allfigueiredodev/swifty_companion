# 03: Campus and Active Location

**What to build:** A Student Profile distinguishes the Student's Campus from their current Active Location and remains clear when the Student is offline.

**Blocked by:** 01: Credentialed Student Lookup.

**Status:** ready-for-agent

- [ ] The Student Profile displays Campus and Active Location as separate labeled details.
- [ ] A Student with an active workstation shows its current location; an offline Student shows `Unavailable` for Active Location.
- [ ] Missing optional location data does not turn a successful Student Lookup into a failure.
- [ ] A failure of any additional required request for these details keeps the person on the lookup view with an error and retry.
- [ ] App-level tests cover active, offline, and failed-request cases through controlled HTTP responses.

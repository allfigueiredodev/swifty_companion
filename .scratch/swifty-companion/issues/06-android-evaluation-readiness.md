# 06: Android Evaluation Readiness

**What to build:** An evaluator can open the source in a local IDE, supply 42 credentials, and assess the complete mandatory Student Lookup and Student Profile experience on Android devices of different sizes.

**Blocked by:** 02: Evaluation Count; 03: Campus and Active Location; 04: Common Core Skills; 05: Common Core Project Results.

**Status:** ready-for-agent

- [ ] An evaluator can follow the documented local credential setup and run the Android app from source without committing secrets.
- [ ] The complete mandatory flow succeeds with a real Student: lookup, loading, Student Profile details, skills, Project Results, and back navigation.
- [ ] Unknown 42 Login, connectivity, authorization, rate-limit, and temporary API failures remain on the lookup view with distinct, useful messages and retry where appropriate.
- [ ] The Student Profile never opens when any required request fails; confirmed empty Evaluation Count shows `0`.
- [ ] Lookup and profile content remain usable on a compact Android screen and a larger Android screen without clipping or overlap.
- [ ] App-level automated tests pass, and the complete flow is manually checked on an Android emulator or device.

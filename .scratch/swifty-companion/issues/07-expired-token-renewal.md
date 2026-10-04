# 07: Expired-token Renewal

**What to build:** After the mandatory app is complete, a person can continue using Student Lookup when the cached 42 OAuth2 token expires, without restarting the Android app.

**Blocked by:** 06: Android Evaluation Readiness.

**Status:** ready-for-agent

- [ ] A valid token continues to be reused across ordinary requests and Student Lookups.
- [ ] When the token expires, the app obtains a replacement and completes the pending Student Lookup.
- [ ] Concurrent requests do not unnecessarily create multiple replacement tokens.
- [ ] If renewal fails, the Student Profile does not open; the lookup view preserves the 42 Login, explains the failure, and permits retry.
- [ ] App-level tests simulate expiry, successful renewal, continued token reuse, and renewal failure through controlled HTTP responses.

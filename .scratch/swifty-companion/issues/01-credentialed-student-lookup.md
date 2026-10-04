# 01: Credentialed Student Lookup

**What to build:** A person can run the Android app with locally supplied 42 credentials, enter an exact 42 Login, and open a basic Student Profile with picture, 42 Login, Common Core level, and back navigation. The app reuses its OAuth2 token and keeps failed lookups on the lookup view.

**Blocked by:** None (can start immediately).

**Status:** ready-for-agent

- [ ] A non-secret configuration example and setup instructions let an evaluator supply credentials locally; the real environment file is ignored by Git.
- [ ] Submitting an exact 42 Login with surrounding whitespace trimmed starts one lookup, shows loading feedback, and prevents duplicate submission.
- [ ] A successful lookup for a Student opens a second view showing the profile picture, 42 Login, and Common Core level; Android back navigation returns to the lookup view.
- [ ] An absent or failed image uses a neutral placeholder without invalidating an otherwise successful lookup.
- [ ] Blank input causes no API request. An unknown 42 Login or account without a Common Core record stays on the lookup view with a not-found message.
- [ ] A token or Student request failure stays on the lookup view, preserves the entry, shows an actionable error, and allows retry.
- [ ] Multiple requests and successive Student Lookups reuse a valid token instead of creating a token for each query.
- [ ] App-level tests drive these behaviors using controlled HTTP responses; a local Android run demonstrates the successful path.

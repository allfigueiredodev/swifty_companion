# Swifty Companion Specification

Status: ready-for-agent

## Problem Statement

For a school evaluation, a person needs an Android application that retrieves a 42 Student by exact 42 Login and clearly presents that Student's Common Core progress. The current application is only the generated Flutter counter example. It has no Student Lookup, Student Profile, 42 API integration, or handling for missing data and request failures.

## Solution

Build an Android Flutter application with a lookup view and a Student Profile view. A person enters an exact 42 Login; the app obtains and reuses a 42 OAuth2 application token, requests the required information from the hosted 42 API, and opens the Student Profile only after every required request succeeds. The profile presents the picture, 42 Login, Common Core level, Campus, Active Location, Evaluation Count, Common Core skills, and every finished Common Core Project Result. The person can return to the lookup view and try another 42 Login. Complete and verify the mandatory experience before adding automatic token renewal as the bonus.

## User Stories

1. As an evaluator, I want to open the project on a local ide to evaluate the project.
2. As a person using the app, I want to begin on a lookup view, so that I know where to enter a 42 Login.
3. As a person using the app, I want to enter a 42 Login, so that I can retrieve a specific Student.
4. As a person using the app, I want surrounding whitespace removed from my entry, so that an accidental space does not prevent a valid Student Lookup.
5. As a person using the app, I want an empty entry to be rejected before a request is sent, so that I receive immediate feedback.
6. As a person using the app, I want to submit an exact 42 Login, so that the app retrieves that Student rather than performing a partial-name search.
7. As a person using the app, I want visible progress while the lookup is running, so that I know the app is working.
8. As a person using the app, I want duplicate submissions prevented while a lookup is running, so that one action does not start redundant requests.
9. As a person using the app, I want an unknown 42 Login reported on the lookup view, so that I can correct it.
10. As a person using the app, I want a 42 account without a Common Core record treated as not found, so that the app shows only Students in its defined scope.
11. As a person using the app, I want network failures reported on the lookup view, so that I understand why no Student Profile appeared.
12. As a person using the app, I want 42 API authorization, rate-limit, and temporary service failures reported clearly, so that I can retry when appropriate.
13. As a person using the app, I want to retain my entered 42 Login after a failure, so that I can retry or edit it without retyping it.
14. As a person using the app, I want a retry action after a request failure, so that I can attempt the Student Lookup again.
15. As a person using the app, I want the Student Profile to appear only when all required requests succeed, so that I never mistake incomplete data for a complete profile.
16. As a person using the app, I want to see the Student's profile picture, so that I can recognize the person retrieved.
17. As a person using the app, I want a neutral picture placeholder if an image is missing or fails to load, so that the profile remains usable.
18. As a person using the app, I want to see the Student's 42 Login, so that I can confirm which Student I retrieved.
19. As a person using the app, I want to see the Student's Common Core level, so that I can understand their progress.
20. As a person using the app, I want to see the Student's Campus, so that I can understand their campus association.
21. As a person using the app, I want to see the Student's Active Location, so that I can see their current workstation location when available.
22. As a person using the app, I want an unavailable Active Location labeled clearly, so that being offline is not confused with a lookup failure.
23. As a person using the app, I want to see the Student's Evaluation Count, so that I know how many completed peer evaluations they performed.
24. As a person using the app, I want a confirmed empty evaluation result shown as zero, so that I can distinguish no evaluations from a failed request.
25. As a person using the app, I want to see each Common Core skill's name, numeric level, and percentage in a progress bar, so that I can understand the Student's skill progress.
26. As a person using the app, I want a clear empty state when no Common Core skills are recorded, so that an empty section does not look broken.
27. As a person using the app, I want to see every finished Common Core Project Result, so that passed and failed work are both represented.
28. As a person using the app, I want repeated attempts at a project shown separately, so that retries do not erase earlier failures or successes.
29. As a person using the app, I want the newest Project Result first, so that recent work is easiest to find.
30. As a person using the app, I want each Project Result to show its project name, passed or failed outcome, final mark when available, and completion date when available, so that I can understand each attempt.
31. As a person using the app, I want missing optional profile values labeled clearly, so that blank space is not mistaken for an app defect.
32. As a person using the app, I want to return from the Student Profile to the lookup view, so that I can retrieve another Student.
33. As a person using the app, I want both views to fit different Android screen sizes, so that I can use the app without clipped or overlapping content.
34. As an evaluator, I want documented local credential setup using a Git-ignored `.env`, so that I can build the app without committing a 42 application secret.
35. As a person using the app, I want the app to reuse its OAuth2 token across requests, so that a new token is not created for every query.
36. As a person using the app, I want the later bonus version to renew an expired token and continue working, so that a long-running app does not stop after token expiry.

## Implementation Decisions

- The delivery target is Android only. Flutter and Dart are already the project's toolchain; web, desktop, and iOS are not acceptance targets.
- The app has two primary views: Student Lookup and Student Profile. Student Lookup takes an exact 42 Login, trims surrounding whitespace, and does not provide autocomplete, partial-name search, or recent searches.
- The app calls the hosted 42 API directly using intra OAuth2 application credentials. A local `.env` supplies credentials for the build, is ignored by Git, and has a non-secret example for evaluator setup. No application backend is part of the project. ADR-0001 records the accepted risk that a secret packaged in an APK is extractable.
- A token is reused across requests and Student Lookups; the app does not request one for each query. Automatic renewal on expiry is implemented after the mandatory experience is complete, as the bonus.
- Only a 42 account with a Common Core record qualifies as a Student. An unknown 42 Login or account without that record produces a not-found result.
- A successful Student Lookup requires all 42 API requests needed for the Student Profile, including the Evaluation Count, to succeed. If any required request fails, the app stays on the lookup view, preserves the entry, explains the failure, and offers retry. A missing optional field within a successful response does not make the request fail.
- Student Profile details are the picture, 42 Login, Common Core level, Campus, Active Location, and Evaluation Count. Campus and Active Location are distinct. Active Location is `Unavailable` when the Student is offline; a missing or failed image uses a neutral placeholder. The expected Student has one Campus.
- Evaluation Count means completed peer evaluations performed by the Student, not evaluations received or correction points. A successful empty result is `0`. A failed count request is a failed Student Lookup, not a zero count.
- Skills come from the Common Core record. Each item shows its name, numeric level, and percentage represented in a progress bar. Order by descending numeric level, then name. An empty set has an explicit empty state.
- Project Results are finished Common Core attempts. Include passed and failed attempts, preserve multiple attempts for the same project, exclude work in progress, and order by completion time newest first. Show the project name, explicit outcome, final mark when present, and completion date when present. Missing optional values are labeled rather than invented.
- The Student Profile supports Android back navigation to the lookup view. The interface uses adaptive constraints and scrolling so that profile content remains accessible on different Android screen sizes.
- Error handling distinguishes not found, connectivity failure, authentication failure, rate limiting, and temporary API failure. It must not navigate to a Student Profile after an incomplete lookup.

## Testing Decisions

- Test externally visible behavior: what a person can enter, see, retry, and navigate, plus requests sent to the 42 API. Do not test private widget structure or implementation details.
- Use one test seam at the HTTP transport used by the 42 API client. Inject a controllable transport in tests, drive the app through its public UI, and return representative 42 token and profile responses. This covers OAuth2 reuse, response mapping, Student Lookup, Student Profile, navigation, and error handling without live network dependence.
- Replace the generated counter widget test with app-level widget tests for a valid Student, unknown login, missing Common Core record, empty skills, offline Active Location, multiple passed and failed Project Results, repeated attempts, back navigation, and small-screen scrolling.
- Exercise failed token, profile, evaluation, and project requests, including network failure and rate limiting. Assert that no Student Profile appears and the lookup view permits retry. Exercise successful zero Evaluation Count separately.
- Verify the later bonus with the same transport seam by making a token expire and checking that a subsequent lookup renews it and continues without creating a token for every ordinary request.
- The existing counter widget test is the only Flutter test prior art in the repository; there are no existing API or contract tests to preserve.
- Perform an early live integration check using locally supplied 42 application credentials to confirm that the API grants access to completed evaluations performed and exposes a reliable count. The documented endpoint is sign-in gated, so this access cannot be assumed from the public documentation alone. Also validate the real profile and project response shapes before finalizing mapping.
- On an Android emulator or device, manually verify the two-view flow, back navigation, image fallback, readable progress bars, and layout on a compact and a larger screen. Human evaluation is the project's final acceptance method.

## CI/CD Decisions

- The source repository is hosted on GitHub. Automation uses GitHub Actions.
- Every push and pull request to `main` runs a CI job that installs Flutter 3.47.2 (stable), the version already used by the project, caches the pub packages, and runs `flutter analyze`, `dart format --output=none --set-exit-if-changed .`, and `flutter test`.
- Automated tests use the HTTP transport seam and do not need 42 credentials or live access to the 42 API.
- `main` is a protected branch. A pull request can be merged only after the CI job succeeds.
- A separate build job produces a debug or profile APK and stores it as a workflow artifact. That job writes `.env` from GitHub Secrets at build time. Secrets are never committed and are never printed in logs.
- Pushing a semantic version tag matching `v*.*.*` starts the CD job. It builds a release APK, signs it with an upload keystore provided as a base64-encoded GitHub Secret plus password and alias secrets, sets the version name and version number from the tag, and publishes the APK on a GitHub Release for that tag.
- The keystore and `key.properties` are ignored by Git. A non-secret example documents the local signing setup.
- A release APK contains the 42 application secret, as recorded in ADR-0001. Confirm before the first public release whether GitHub Releases stay on a private repository or a public release includes a note that the packaged secret is extractable.

## Out of Scope

- iOS, web, and desktop delivery.
- Play Store publication.
- A backend service, 42 user sign-in, and data synchronization to a local account.
- Partial-name search, autocomplete, recent searches, and search history.
- Phone number, email, wallet, correction points, historical locations, and individual evaluation records.
- Projects outside the Common Core and unfinished project attempts.
- Automatic token renewal in the initial mandatory release; it is a later bonus slice after mandatory behavior is verified.

## Further Notes

- The PRD requires the latest available 42 API version and a defense of dependency choices. Check the available API version and development tool versions when implementation begins.
- Access to the completed-evaluations-as-corrector endpoint with a basic application token remains an integration risk. Validate it early with real credentials. If it is denied, the Evaluation Count requirement needs a new product or authorization decision before the spec can be considered fully implemented.
- `.env` prevents committing credentials; it does not make an APK containing the application secret confidential. The intended evaluation path remains source with local credential setup, as recorded in ADR-0001. Signed APKs published from CI inherit the same caveat; see CI/CD Decisions.

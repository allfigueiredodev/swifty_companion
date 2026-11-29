# 00: GitHub and Continuous Integration

**What to build:** The project is published to GitHub. Every push and pull request to `main` runs analyze, format, and test with the project's Flutter version. `main` is protected so a failing pull request cannot be merged. A CI job also produces an APK artifact, writing `.env` from GitHub Secrets at build time.

**Blocked by:** None (can start immediately).

**Status:** ready-for-agent

- [ ] The local repository is published to GitHub and `main` is the default branch.
- [ ] A GitHub Actions workflow runs on every push and pull request to `main`.
- [ ] The workflow installs Flutter 3.47.2 (stable), caches pub packages, and runs `flutter analyze`, `dart format --output=none --set-exit-if-changed .`, and `flutter test`.
- [ ] CI tests pass without 42 credentials or live access to the 42 API.
- [ ] `main` is protected so a pull request can be merged only after CI succeeds. A deliberately failing format or test change on a pull request is blocked.
- [ ] A build job produces a debug or profile APK and stores it as a workflow artifact.
- [ ] That job writes `.env` from GitHub Secrets at build time. Secrets are not committed and do not appear in workflow logs.
- [ ] The real environment file remains ignored by Git; a non-secret example documents local setup.

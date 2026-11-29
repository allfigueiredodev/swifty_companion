# 08: Signed Release on Tag

**What to build:** Pushing a semantic version tag builds a signed release APK, sets the version name and number from the tag, and publishes the APK on a GitHub Release. Signing materials stay out of Git. The signed APK can be verified and installed on an Android emulator.

**Blocked by:** 00: GitHub and Continuous Integration; 01: Credentialed Student Lookup.

**Status:** ready-for-agent

- [ ] Release signing in the `android/app` Gradle configuration reads `key.properties` or environment variables.
- [ ] The keystore and `key.properties` are ignored by Git. A non-secret example and setup instructions document local signing without committing secrets.
- [ ] Pushing a tag matching `v*.*.*` runs a GitHub Actions workflow that builds a signed release APK.
- [ ] Version name and version number are derived from the tag.
- [ ] The signed APK is published as an asset on a GitHub Release for that tag.
- [ ] The upload keystore (as a base64 secret), passwords, and key alias come from GitHub Secrets and are not printed in workflow logs.
- [ ] The signed APK verifies with `apksigner` and installs on an Android emulator.
- [ ] The release accounts for ADR-0001: GitHub Releases are kept on a private repository, or the Release notes state that the packaged 42 application secret is extractable.

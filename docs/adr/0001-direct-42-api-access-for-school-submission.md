# Access the 42 API directly from the Android app

For this school submission, Swifty Companion will call the hosted 42 API directly using application credentials supplied from a local, Git-ignored `.env` file at build time. This keeps the project client-only, as intended, but the application secret packaged in an APK can be extracted; `.env` protects the source repository, not the installed app. A server-held secret was considered and rejected because operating an additional service is outside this project's intended scope.

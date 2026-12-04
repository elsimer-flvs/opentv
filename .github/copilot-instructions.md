# OpenTV development instructions

## Windows build and test

- Use PowerShell from the repository root with JDK 17+ and Android SDK platform 36
  configured through `ANDROID_HOME` or `local.properties`.
- `.\gradlew.bat assembleDebug` builds both debug flavors; the GitHub APK is in
  `app\build\outputs\apk\github\debug\`. Use `.\gradlew.bat assembleGithubDebug`
  to build only that flavor.
- `.\gradlew.bat assemblePlayDebug` builds the Play debug flavor.
- `.\gradlew.bat test` runs the unit tests for the configured variants.

## Design and compatibility

- Keep the app local-first: no project-hosted backend or mandatory cloud service.
  Preserve user-controlled LAN and NAS features and protect provider credentials.
- Keep GitHub builds compatible with Android TV, Fire TV/Fire OS and phones; do
  not introduce Google Play Services dependencies that break Fire OS.
- Ensure TV screens are usable with a D-pad: provide initial focus, visible focus
  and working directional/OK navigation. Follow existing focus patterns; keep
  modifier chains stable and, where both are needed, put `clickable()` before
  `focusable()`.
- Preserve user data during catalogue refreshes and Room migrations. Consult
  `docs\ARCHITECTURE.md`, but check the current implementation too.

## Git and releases

- Make custom changes on feature branches based on `main`; push them to `origin`.
  Fetch upstream updates from `upstream` and integrate them into the fork without
  pushing custom work to `upstream` or rewriting shared history.
- Release tags matching `v*` trigger `.github\workflows\release.yml` when pushed.
  Follow `docs\RELEASING.md`, including versioning and signing guidance; do not
  create or push a release tag without the user's approval.

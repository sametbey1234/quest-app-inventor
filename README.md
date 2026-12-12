# QuestUP — MIT App Inventor + automatic GitHub Releases

## What is included
- `QuestUP.aia` — five game/app screens plus a dedicated update screen. Screen1 explicitly uses the `Device Default` theme to avoid the AppCompat startup crash reported on some builds.
- `.github/workflows/release.yml` — GitHub Actions pipeline adapted from the public `further-app-inventor` workflow.
- `scripts/build_apk.sh` and `scripts/generate_yail.mjs` — headless YAIL generation and MIT App Inventor BuildServer APK build.

## Automatic release behavior
A push to `main` that changes `QuestUP.aia` automatically:
1. Validates the AIA archive and reads `versionname` from `youngandroidproject/project.properties`.
2. Builds the APK using MIT App Inventor's BuildServer method.
3. Creates a GitHub Release tagged `v<versionname>` and attaches both `QuestUP.aia` and the APK.

No manual Git tag or manual “Draft a release” step is needed. The workflow stops with a clear error if that tag already exists; increase the version before publishing another release.

The project currently expects `versionname=1.0`, so the first automatic release is `v1.0`. The workflow also verifies the AIA's built-in update-check version string matches the release tag.

## App update behavior
- On launch, the app checks `https://api.github.com/repos/sametbey1234/quest-app-inventor/releases/latest`.
- If the newest tag is different from the app's current tag `v1.0`, it opens the Update screen and an “İndir / Sonra” dialog.
- “İndir” opens the GitHub Release page. The user downloads the APK and accepts Android's installer prompt; the app cannot silently install or replace itself.

## Upload to the repository
The current GitHub repository initially contains only `LICENSE`. Upload the **contents** of this starter folder (not the enclosing folder) to the root of `sametbey1234/quest-app-inventor`, preserving `.github/workflows/` and `scripts/`. Commit to `main`. Once the AIA is included, the workflow starts and publishes `v1.0` automatically.

## Publish the next version
1. In App Inventor, set `versionname` to `1.1` and update the built-in current tag in the update-check blocks from `v1.0` to `v1.1`.
2. Export the updated project as `QuestUP.aia`, replacing the file in the repository.
3. Commit the AIA to `main`. Actions automatically builds and publishes Release `v1.1` with the APK and AIA.

Use the same GitHub Actions build pipeline for every release. This is a new app package named `QuestUP`, separate from the earlier `QuestArcade` app.

## Third-party build method
The workflow and scripts are adapted from the public Apache-2.0 project `https://github.com/baharmikail58-crypto/further-app-inventor`. See `THIRD_PARTY_NOTICES.md` and `LICENSE`.

# QuestUP — MIT App Inventor + GitHub Releases

## What is included
- `QuestUP.aia` — five-screen game app (home, number game, quiz, scores, settings) plus `UpdateScreen`.
- `.github/workflows/release.yml` — GitHub Actions workflow adapted from the public `further-app-inventor` pipeline.
- `scripts/build_apk.sh` and `scripts/generate_yail.mjs` — headless YAIL generation and MIT App Inventor BuildServer APK build.

## Current update settings
- GitHub repo: `sametbey1234/quest-app-inventor`
- Current release tag expected by the app: `v1.0`
- App checks the GitHub latest-release endpoint at startup. If the latest tag differs, it opens an update screen and a choice dialog. “İndir” opens the GitHub Release page; the user downloads the APK and confirms Android installation. It cannot silently install an APK.
- To update the app's own current-version constant for a future release, edit `v1.0` in the `Screen1` auto-check blocks and the `Settings` blocks in App Inventor, then change `versionname` in the project to `1.1` for tag `v1.1`.

## Put this into the GitHub repository
Upload the contents of this folder (not the enclosing folder) to the root of `sametbey1234/quest-app-inventor`, preserving the `.github/workflows/` and `scripts/` directories. The repo currently only has its license, so this supplies the first AIA and workflow.

Recommended first push:
1. Add all files to the `main` branch.
2. Wait for the `Build APK & Publish Release` workflow to run. A push to `main` builds an APK artifact.
3. Create and push tag `v1.0` to publish the initial GitHub Release with both `QuestUP.aia` and the built APK.
4. Install the APK from that Release. Use the same GitHub Actions build pipeline for every later version to preserve package/signing continuity.

For the next version, update the AIA and `versionname` to `1.1`, update the app's current tag constant to `v1.1`, push to `main`, then push tag `v1.1`. The workflow publishes the AIA and APK as release assets.

## Notes
- The internal project/package name is `QuestUP`; it is a new app package, separate from the earlier `QuestArcade` app.
- The source is built with the official MIT App Inventor BuildServer method and a headless Blockly/YAIL pass, following the referenced pipeline.
- This is source + CI configuration; the first APK is produced by GitHub Actions after upload.

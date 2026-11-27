# YtClip

An Android video and audio downloader, based on [YTDLnis](https://github.com/deniscerri/ytdlnis) and powered by
[yt-dlp](https://github.com/yt-dlp/yt-dlp). Licensed under GPL-3.0. See `NOTICE.md` for what was changed.

## Build

Requires JDK 17. The Gradle wrapper downloads Gradle 8.13 on first use.

```bash
touch local.properties keystore.properties
chmod +x gradlew
./gradlew assembleGithubRelease     # the full-featured flavor
```

APKs are written to `app/build/outputs/apk/github/release/`, one per CPU type plus a universal one. Most phones
need the `arm64-v8a` file. Without a release keystore the APK is signed with the debug key, so uninstall the old
version before installing a new build.

| Flavor | Task | Notes |
|---|---|---|
| `github` (default) | `assembleGithubRelease` | Bundles the YTDLnis runtime packages |
| `foss` | `assembleFossRelease` | Same packages, without the install-packages permission |
| `izzy` | `assembleIzzyRelease` | Uses the youtubedl-android library from Maven Central |

## Check a built APK

```bash
python3 tools/verify_apk.py app/build/outputs/apk/github/release/YtClip-*-arm64-v8a-release-github.apk \
  --gradle-file app/build.gradle --skip-permissions --skip-engines
```

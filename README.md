# NRI Swadesh Desk — Android app (TWA wrapper)

A [Trusted Web Activity](https://developer.chrome.com/docs/android/trusted-web-activity/)
wrapper around https://swadeshdesk.com, generated with
[Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap). This repo holds
only the generated Android project and its configuration — all app code and
content live in the (private) web service it opens.

- Package: `com.swadeshdesk.app`
- Opens: `https://swadeshdesk.com` (verified via
  `https://swadeshdesk.com/.well-known/assetlinks.json`)
- Releases: signed APKs on [GitHub Releases](../../releases) — free
  distribution, no app-store fee. Install by downloading the APK and allowing
  installs from your browser/file manager; update by downloading the new APK
  (same signing key, so updates install in place). Web content updates
  instantly without an APK update.

## Build

Requires JDK 17, the Android SDK, and Node:

```sh
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=$HOME/Library/Android/sdk   # macOS default; adjust as needed
npx @bubblewrap/cli doctor                       # check JDK 17 + SDK paths are configured
npx @bubblewrap/cli update --skipVersionUpgrade  # regenerate android/ from twa-manifest.json
export BUBBLEWRAP_KEYSTORE_PASSWORD=...   # release keystore password
export BUBBLEWRAP_KEY_PASSWORD=...        # release key password (same value)
npx @bubblewrap/cli build      # → app-release-signed.apk (+ .aab)
```

Bubblewrap stores the JDK/SDK paths in `~/.bubblewrap/config.json`
(`bubblewrap updateConfig` sets them). The signing keystore is **not** in
this repo: `twa-manifest.json` points at `./android.keystore` (gitignored) —
symlink or copy the release keystore there locally. Losing it means installed
apps can never be updated in place again.

## Versioning

Bump `appVersion` / `appVersionCode` in `twa-manifest.json`, rebuild,
tag `vX.Y.Z`, and attach `app-release-signed.apk` (as `swadeshdesk.apk`) plus
its SHA-256 to the release.

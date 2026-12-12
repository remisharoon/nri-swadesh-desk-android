# Publishing status — free markets

App: `com.swadeshdesk.app` v1.0.0 · APK (1.1 MB, signed) + AAB attached to
[v1.0.0](../../releases/tag/v1.0.0) · source MIT (this repo) · Fastlane
metadata in `fastlane/metadata/android/en-US/`.

| Market | Cost | Status |
|---|---|---|
| Own website (swadeshdesk.com footer) | $0 | ✅ Live — link to GitHub Releases APK |
| GitHub Releases | $0 | ✅ Live — v1.0.0 APK + AAB + SHA-256 |
| Obtainium (direct deep link) | $0 | ✅ Works today: `obtainium://add/https://github.com/remisharoon/nri-swadesh-desk-android` (linked from site footer) |
| Obtainium searchable apps list | $0 | ⏳ Not eligible yet — their criteria require ≥35 stars and repo ≥4 months old. Re-request after ~2026-04-12 if starred |
| IzzyOnDroid | $0 | 📝 Ready to file (below) — attempted 2026-12-12: email to team@izzyondroid.org failed (Outlook mailbox SMTP AUTH disabled, 535) and Codeberg signup is anti-bot gated (Anubis, needs a human browser). Create a Codeberg account, then file with the text below |
| F-Droid (main) | $0 | 📝 RFP ready (below) — needs a GitLab account; note their rules also want 3+ months of public development and native enhancements beyond a website wrapper, so expect an uphill review |
| Samsung Galaxy Store | $0 fee | 🔒 Blocked on owner — needs commercial seller status + D-U-N-S identity verification in Seller Portal (seller.samsungapps.com). Upload the AAB from the release once approved |
| Huawei AppGallery | $0 fee | 🔒 Blocked on owner — needs Huawei ID + identity verification (ID + bank card) in AppGallery Connect. Note: TWA needs Chrome, which Huawei phones without Google services may lack |
| Aptoide / Uptodown / APKPure | $0 | 🔒 Blocked on owner — each needs a developer account (email signup); upload the signed APK from the release. APKPure mirrors re-host without control — optional |
| Google Play | **$25 one-time** | ⛔ Excluded by the $0 constraint. Same signing key/AAB path stays open if ever paid |
| Amazon Appstore | $0 | ⛔ Closed for phones Aug 2025 (Fire devices only) |

## IzzyOnDroid — ready-to-paste inclusion request

Attempted 2026-12-12 from the agent environment — could not complete:
email to team@izzyondroid.org failed with Outlook `535 SmtpClientAuthentication
is disabled for the Mailbox` (that mailbox's SMTP AUTH is off — note this may
also affect OTP email sends; check/re-enable SMTP AUTH or move sending to a
provider behind the mailer interface), and Codeberg account signup sits
behind an Anubis anti-bot challenge (`/user/sign_up` → “Making sure you're
not a bot!”) that needs a human browser.

To finish (2 minutes): open https://codeberg.org/user/sign_up in a browser,
register (suggested username `swadeshdesk`, email `support@swadeshdesk.com`),
verify the email, then file at
https://codeberg.org/IzzyOnDroid/repodata/issues/new using their New App
Request template with:

- **Name:** NRI Swadesh Desk
- **Package:** `com.swadeshdesk.app`
- **Source:** https://github.com/remisharoon/nri-swadesh-desk-android (MIT)
- **APK:** https://github.com/remisharoon/nri-swadesh-desk-android/releases/latest/download/swadeshdesk.apk
  — developer-signed, ~1 MB, tagged releases `vX.Y.Z` matching versionName
- **What it is:** A Bubblewrap-generated Trusted Web Activity wrapping
  https://swadeshdesk.com — the wrapper APK itself contains no SDKs, ads, or
  trackers (AndroidX Browser only), no permissions beyond Internet. The
  wrapped web service is a commercial assistance portal for NRIs; it uses
  Google Analytics and Clerk sign-in on the web side, which reviewers will
  see on first load — disclosed here upfront for an AntiFeatures decision
  (expect at least NonFreeNet).
- **Metadata:** Fastlane layout in this repo (`fastlane/metadata/android/en-US/`)
  with icon and screenshot; privacy policy https://swadeshdesk.com/privacy

## F-Droid — ready-to-paste RFP

File at https://gitlab.com/fdroid/rfp/issues/new (GitLab account required):

- **App name:** NRI Swadesh Desk
- **Package id:** `com.swadeshdesk.app`
- **Source repo:** https://github.com/remisharoon/nri-swadesh-desk-android
- **License:** MIT
- **Description:** Bubblewrap TWA wrapper (no trackers/ads/GMS in the APK)
  opening https://swadeshdesk.com full-screen; server-side content updates
  instantly. The web service uses Google Analytics and Clerk — expect a
  NonFreeNet anti-feature. Build: `bubblewrap update --skipVersionUpgrade`
  + `bubblewrap build` (see README); dependencies are `androidx.*`
  libraries from Google Maven.

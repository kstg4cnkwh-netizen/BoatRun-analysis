# BoatRun - instructions for Claude

BoatRun is a rowing app for rowers, coxes and coaches. David is the only developer and a
competitive masters sculler. He has basic coding skills.

## How to work with David
- Keep answers short and plain. Skip explanations unless he asks.
- One feature or fix at a time. Don't bundle unrelated changes.
- Edit the files directly. He doesn't paste code, so never hand him snippets or line numbers.
- When something can't be tested here (on the water, on the erg, on a real phone), say what he
  should check on the phone.
- Say clearly when a **native** file changes (anything under `ios/` or `android/`, Swift or
  Java). Those need `npx cap sync` and a rebuild in Xcode / Android Studio. HTML-only changes
  just need `npx cap sync`.
- Tell him when a Cloudflare Worker or the Firebase database rules change. He deploys those himself.

## Repositories and apps
| Repo | Visibility | What's in it |
|---|---|---|
| `BoatRun-metrics` | **private** | The Capacitor 8 project (the `BoatRunMetricsApp` folder on the Mac). Metrics, the phone app, is `www/index.html`: one big single-file HTML/JS/CSS app. Native code in `ios/` and `android/`. Cloudflare Workers and Firebase rules in `backend/`. |
| `BoatRun-analysis` | **public** | The Analyser (desktop web app for post-session analysis, single file) and the website pages. |
| `BoatRun-viewer` | **public** | The Viewer: the live squad map for spectators. Always free, no gating. |

- Workers run at `https://<name>.davidmacready74.workers.dev` (boatrun-squad, boatrun-garmin, boatrun-geo, boatrun-packs, boatrun-drive-auth and others).
- Metrics used to be handed over as `Metrics_YYMMDD_N.html` files. Now there is only `www/index.html`, and the build number lives in `APP_BUILD`.

- iOS bundle / Android package: `com.davidmacready74.boatrunmetrics`. App Store id `6792436401`.
- Firebase Realtime Database: `https://boatrun-default-rtdb.asia-southeast1.firebasedatabase.app`
- Subscriptions: RevenueCat, entitlement id `BoatRun Pro` (never rename).
- iOS plugins are registered in `MediaPermission.swift` (the CAPBridgeViewController subclass).
  Android plugins (`BoatVideoPlugin`, `VideoFolderPickerPlugin`) are registered in
  `MainActivity` with `registerPlugin(...)` **before** `super.onCreate`.
- **`BoatRun-analysis` deploys to the live site on every push to `main`** (GitHub Pages,
  `scripts/build.js` obfuscates). Merge Analyser and website changes to `main` straight after
  testing (headless check passes, no page errors), then check the Pages deploy succeeded.
  Never merge untested work. Metrics and `BoatRun-viewer` still go to `main` only when asked.
- `BoatRun-analysis` and `BoatRun-viewer` are public: anyone can read every file in them.
  Never put Metrics, Worker code or anything private there. Treat a push to either repo's
  `main` as going live.

## Build numbers and versions
- Every change to Metrics updates `const APP_BUILD = 'Metrics_YYMMDD_N (x.y.z)';`. N goes up
  by one each time. It is saved in every session JSON and debug CSV.
- Every change to the Analyser updates `<meta name="br-build" content="Analyser_YYMMDD_N">`.
- The app version (x.y.z) only changes when David says. He also sets it in Xcode and in
  `android/app/build.gradle` (versionName, and versionCode +1).
- Commit each finished change with a message like `Metrics_261204_102: erg curve labels`.
  Don't push unless asked (except Analyser and website changes, which go straight to `main`).

## Editing these big single files
- Make exact, small replacements. Check each anchor matches exactly once before replacing.
- Don't reformat, re-indent or reorder code you didn't need to change.
- After editing, syntax-check every inline `<script>` (extract and run `node --check`).
- Test in a headless browser (Playwright + Chromium) when you can: load the page, stub
  Capacitor plugins, drive the feature, take screenshots, and check there are no page errors.
- Keep the dated comments style: `/* 6 Dec: why this is here */`.

## Rules that are easy to break
- The phone is mounted **facing the back of the boat** (stern) when rowing, facing the bow
  when coxing. `axFast` is negative during the drive; that negation is intentional.
- Screen changes go through `showTab()` / `enterLive()`. Never toggle `.active` by hand.
- Fixed overlays need explicit safe-area spacer bars, not just `padding-top`.
- The custom WKUIDelegate must implement alert/confirm/prompt, or `confirm()` silently breaks.
- Erg mode shows exactly what the PM5 reports: no app-side medians or averaging. Erg force
  curves start at 0. CSAFE: big-endian, force curve in whole lbf.
- The live app shows live results only. Everything else belongs in the Analyser.
- No grey labels on live screens. They can't be read in bright sun.
- Every action should look instant. Do slow work (deletes, uploads) in the background.
- Storage: session summaries in localStorage (often nearly full), bodies in IndexedDB
  (`BodyDB`), raw traces in `TraceDB`. Don't put anything big in localStorage.
- Same processing on iPhone and Android, so curves and numbers match.

## Plans and gating (Basic = free, Pro = paid)
- Free: recording (time-capped), pace/rate/DPS/HR, Drive saving, all exports, Viewer,
  joining a squad (position only).
- Coaching is fully free: every coach feature, including filming and saving coach videos and
  sending instant replays. Receiving a coach replay needs Pro (on the rower's phone).
- Pro: full metrics, stroke curve, templates, workouts, sectors, navigation lines, race plans,
  Garmin, Strava / intervals.icu sync, calendar, sending sessions and live data to a coach,
  saving videos, Analyser multi-session compare and video overlay.
- Videos: anyone can preview. Saving needs Pro, except a coach's video made only of squad
  sessions. Head to Head with a friend: both need Pro. Making a share link needs Pro.
- Viewer is always fully free.

## Release notes
- App Store (What's New and Notes for Reviewer): plain ASCII in a code block. No bullets,
  dots, dashes or special symbols, because App Store Connect rejects them. Never mention
  Android problems.
- Google Play: wrap in `<en-US>` ... `</en-US>`, in a code block, 500 characters or fewer.

## Never commit
Signing keys and passwords: `*.jks`, `*.keystore`, `keystore.properties`, `*.p8`, `.env`,
App Store Connect API keys. If one turns up in `git status`, stop and tell David.

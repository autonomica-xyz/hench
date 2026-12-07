# Hench

**Turn your Android phone into a worker that earns sats.**

Hench is a ContextVM worker that lives on your phone, part of
[autonomica.xyz](https://autonomica.xyz). It offers tools as paid services
over Nostr — media downloads (powered by yt-dlp), real-browser page fetches,
screenshots, whole-site scrapes, and Google searches — plus user-installed
Python script tools. A client requests
a tool call, pays a Lightning invoice, and Hench does the work: it fetches
the media, uploads the result to a Blossom server, and hands back a link.
The sats land in the wallet on your phone.

<p align="center">
  <img src="docs/screenshots/dashboard.png" width="270" alt="Hench dashboard with the worker ON" />
  <img src="docs/screenshots/wallet.png" width="270" alt="Hench wallet showing earnings and Lightning send/receive" />
  <img src="docs/screenshots/settings.png" width="270" alt="Hench settings for relays, Blossom servers, and worker name" />
</p>

## How it works

1. **Turn the worker on.** One big button. Hench announces itself on Nostr
   relays and starts listening for jobs.
2. **A client sends a job.** Someone (usually an AI agent) calls one of the
   advertised tools — `download_media`, `web_fetch`, `page_screenshot`,
   `site_scrape`, `web_search`, or an installed script tool. Hench quotes a
   price in sats.
3. **They pay, you earn.** Hench creates a Lightning invoice through its
   built-in [Breez Spark](https://spark.money) wallet. Payment settles,
   Hench runs the job, uploads the result to Blossom, and delivers the link.

Everything runs on the phone — no server to rent, no account to create.

## What you get

- **A worker, not a server.** Hench runs as a foreground service with a
  simple dashboard: worker on/off, sats earned, jobs executed, and live
  status of the latest job.
- **A real Lightning wallet.** Earnings settle to a built-in Breez Spark
  wallet you control. Send and receive sats right from the app, or export
  the recovery words to any Spark-compatible wallet. The Wallet screen can
  also mint an NWC (Nostr Wallet Connect) URI so other apps can spend from
  the wallet — keep that URI private. Prefer your own wallet for earnings?
  Connect over NWC in Settings instead.
- **yt-dlp under the hood.** The same engine that powers the web's best
  media downloader, bundled on-device and kept up to date.
- **Real-browser tools.** `web_fetch` and `page_screenshot` render pages in
  an offscreen WebView with a real Chromium fingerprint — bot-checked pages
  that datacenter fetchers can't reach. Renders run in an isolated,
  unauthenticated WebView profile, so a paying client never sees your logged-
  in sessions; private/internal hosts are refused outright. Text renders
  (`web_fetch`, `site_scrape`) skip images and web fonts and stop waiting once
  the network goes quiet. `site_scrape` crawls a whole site the same way
  (same-host links, breadth-first, three pages at a time, up to 50 pages),
  seeded from the site's sitemap.xml/robots.txt when present, and delivers
  every page's title and text as one JSONL file on Blossom, billed per
  requested page. `web_search` renders google.com/search in the same isolated
  offscreen WebView — the phone's residential IP is the anti-bot asset — and
  returns parsed title/url/snippet per result. Isolated profiles need a
  current WebView — on Android 7–9 that is Chrome, on 10+ Android System
  WebView.
  Where the WebView lacks them, the worker doesn't advertise browser tools
  and Settings links to the WebView update.
- **Script tools.** Import a ZIP containing `manifest.json` and `script.py`
  through Settings to add a tool running on the bundled Python. Script tools
  have full app access — only enable packages you trust.
- **You set the prices.** Per-hour rates for audio and video, a base
  price per job, and working hours — all configurable in Settings.
- **Open coordination.** Jobs and results flow over Nostr; files are
  stored on Blossom servers. No middleman, no platform fee.
- **Free callers.** Operators can whitelist their own npub(s) in Settings so
  their tool calls skip the payment invoice entirely.

## Getting started

1. Install Hench on Android API 24+. Both arm64 and x86_64 native runtimes
   are bundled; curl TLS impersonation is arm64-only. Device verification
   currently covers arm64.
2. Open the app once. First launch automatically creates the Spark wallet,
   derives the worker identity, and turns the worker on.
3. Open **Settings → Wallet → Copy recovery words** to back up the 12
   words. Do this first; the words are the only way to restore your
   earnings (they recover the Nostr identity too).

## For developers

Source: <https://github.com/autonomica-xyz/hench>

Building requires JDK 17+ and Android SDK API 37 / build-tools 37.0.0. The build embeds a
Breez Spark API key, taken from the `BREEZ_API_KEY` environment variable (CI
secret) or, if unset, from a gitignored `breez.txt` at the repo root (either a
bare key or `BREEZ_API_KEY=...`). Use your own Breez key — never commit or
print it:

```bash
./gradlew assembleRelease
```

GitHub Actions builds a release APK on every push to `main` and publishes each
`v*` tag as a release (`.github/workflows/android-release.yml`). Releases are
unsigned until the `ANDROID_KEYSTORE_B64`, `ANDROID_KEYSTORE_PASSWORD`,
`ANDROID_KEY_ALIAS` and `ANDROID_KEY_PASSWORD` repository secrets are set.

Build the local native AARs before Gradle: follow `native-python/`,
`native-curl/`, `native-ffmpeg/`, `native-spark/`, and `native/`. Their pinned
inputs and patches replace vulnerable payloads embedded in the published
wrapper packages; a Maven version bump alone does not update those binaries.
The Python runtime documentation records the remaining upstream Expat risk.
Release shrinker rules must preserve JNA/UniFFI structure and callback names.
Verify the minified wallet too: debug builds do not exercise those rules.
NWC uses NIP-04's unescaped Base64 IV format; incoming wallet responses are
authenticated and correlated before decryption.

Unit tests: `./gradlew testDebugUnitTest`. Instrumented tests under
`src/androidTest` are written to run against an isolated QA applicationId
(`net.nostr.hench.qa`) — never against an install holding a real wallet.

## License

MIT for Hench's own code (see [LICENSE](LICENSE)). Bundled components retain
their licenses; the youtubedl-android wrappers and FFmpeg build impose GPL
distribution obligations. Before distributing an APK, provide the applicable
corresponding source and build inputs, not just the license text. Component
provenance is recorded in `native-*/` and `src/main/assets/third_party_notices.txt`.

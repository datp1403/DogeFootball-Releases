<div align="center">

<br />

<img src="assets/logo/doge_logo.png" alt="DogeFootball Official Logo" width="320" />

<h1>DOGEFOOTBALL</h1>

<h3><strong>Your Football. Your Screen.</strong></h3>

<p>
  An Android TV football application built for a native, remote-friendly viewing experience.
</p>

<p>
  <a href="https://github.com/datp1403/DogeFootball-Releases/releases"><img src="https://img.shields.io/badge/Platform-Android%20TV-16A34A?style=for-the-badge&logo=android&logoColor=white" alt="Android TV" /></a>
  <a href="#compatibility"><img src="https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-1F2937?style=for-the-badge&logo=android&logoColor=22C55E" alt="Android 6.0+" /></a>
  <a href="#download-dogefootball"><img src="https://img.shields.io/badge/ABI-ARM32%20%2F%20armeabi--v7a-15803D?style=for-the-badge" alt="ARM32 / armeabi-v7a" /></a>
  <a href="https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.4"><img src="https://img.shields.io/badge/Release-v1.4-16A34A?style=for-the-badge" alt="Release v1.4" /></a>
  <a href="https://github.com/datp1403/DogeFootball-Releases/releases"><img src="https://img.shields.io/github/v/release/datp1403/DogeFootball-Releases?style=for-the-badge&label=GitHub%20Releases&color=22C55E" alt="GitHub Releases" /></a>
</p>

<p>
  <a href="https://github.com/datp1403/DogeFootball-Releases/releases/download/v1.4/DogeFootball-v1.4-arm32-release.apk"><img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD%20APK-v1.4%20(ARM32)-22C55E?style=for-the-badge" alt="Download DogeFootball APK" /></a>
  &nbsp;
  <a href="#installation-guide"><img src="https://img.shields.io/badge/%F0%9F%93%96%20INSTALL%20GUIDE-Android%20TV-1F2937?style=for-the-badge" alt="Installation Guide" /></a>
  &nbsp;
  <a href="#screenshots-gallery"><img src="https://img.shields.io/badge/%F0%9F%96%BC%20SCREENSHOTS-7%20Views-1F2937?style=for-the-badge" alt="Screenshots Gallery" /></a>
</p>
</div>

## Overview

**DogeFootball** is a lightweight, 100% native Android TV application designed around living-room **D-pad remote control** navigation, crisp **1080p** leanback visuals, and reliable **Media3 ExoPlayer** video playback. Engineered to run smoothly even on constrained **Android 6.0 (API 23)** ARM32 televisions with 1–1.5 GB RAM, it removes heavy WebView overhead in favor of a fast native UI.

> [!NOTE]
> **Release Status:** **`v1.4`** is the official Android TV ARM32 release. Verified on Emulator API 23 (`21/21`), Emulator API 36 (`21/21`), unit tests (`502/502`), and Sony BRAVIA 4K UR3 via ADB (including 45-minute memory soak, HPROF leak checks, and 11-minute continuous LIVE playback). Physical TV remote feel feedback is still welcome via [Issues](https://github.com/datp1403/DogeFootball-Releases/issues).

---

## Screenshots Gallery

All screenshots below are captured directly from the running DogeFootball Android TV build (1920×1080 leanback UI, zero mockups).

<div align="center">

<p><strong>Home And Hero Match Carousel &amp; Curated Match Rows</strong></p>
<img src="assets/screenshots/01-home.jpg" alt="DogeFootball Home Screen" width="100%" />

<br /><br />

<table>
  <tr>
    <td width="50%" align="center">
      <p><strong>Live Matches</strong><br /><sub>Real-time status indicator &amp; quick match search</sub></p>
      <img src="assets/screenshots/02-live.png" alt="DogeFootball Live Tab" width="100%" />
    </td>
    <td width="50%" align="center">
      <p><strong>Match Schedule</strong><br /><sub>Matches organized by date (VN time) &amp; competition</sub></p>
      <img src="assets/screenshots/03-schedule.jpg" alt="DogeFootball Schedule Tab" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <p><strong>League Artwork Collection</strong><br /><sub>Browse tournaments with custom dark-theme cards</sub></p>
      <img src="assets/screenshots/04-leagues-v2.jpg" alt="DogeFootball Leagues Grid" width="100%" />
    </td>
    <td width="50%" align="center">
      <p><strong>Match Details</strong><br /><sub>Team badges, kickoff clock, stream selector &amp; related fixtures</sub></p>
      <img src="assets/screenshots/05-detail-v2.jpg" alt="DogeFootball Match Detail Screen" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <p><strong>Native Video Playback (Media3)</strong><br /><sub>TV remote controls for Play/Pause, Quality &amp; Back</sub></p>
      <img src="assets/screenshots/06-player-v3.jpg" alt="DogeFootball Media3 Player" width="100%" />
    </td>
    <td width="50%" align="center">
      <p><strong>Settings</strong><br /><sub>Switch between 3 native data sources, customize HTTPS source URLs &amp; quality</sub></p>
      <img src="assets/screenshots/07-settings.jpg" alt="DogeFootball Settings Screen" width="100%" />
    </td>
  </tr>
</table>

</div>

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>&#x1F4FA; Native Android TV Interface</h4>
      <p>Purpose-built 1080p leanback layout with full-bleed hero banners, crisp dark theme (<code>#08090D</code>), and zero browser/WebView runtime overhead.</p>
    </td>
    <td width="50%" valign="top">
      <h4>&#x1F3AE; D-pad Remote Navigation</h4>
      <p>Predictable focus rings, scale elevation feedback, smart Back-button return behavior, search input, and scroll restoration built for TV remotes.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>&#x1F4C5; Football Match Schedules</h4>
      <p>Upcoming, Live, Today, League, and Favorite Team buckets sorted in Vietnam time (GMT+7), with instant search across clubs and tournaments.</p>
    </td>
    <td width="50%" valign="top">
      <h4>&#x1F3C6; League Artwork Collection</h4>
      <p>Bundled custom cards for major competitions (Premier League, La Liga, Serie A, Bundesliga, Champions League, V.League, A-League, and more) plus balanced pitch-circle fallbacks.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>&#x1F50D; Rich Match Details</h4>
      <p>Club crests, stadium/venue enrichment, favorite team toggling, multiple stream selection, and quick jump to related matches.</p>
    </td>
    <td width="50%" valign="top">
      <h4>&#x25B6;&#xFE0F; Native Media3 Playback</h4>
      <p>Powered by AndroidX Media3 ExoPlayer supporting HLS, DASH, and progressive MP4 streams with selectable quality presets (Auto / 720p / 1080p).</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>&#x1F4E1; Configurable Data Sources</h4>
      <p>Choose right inside <strong>Settings</strong> between <strong>DogeFootball Native (gavang33.live)</strong>, <strong>Native Gà Vàng 24h</strong>, or offline <strong>Demo Mode</strong>, and customize the HTTPS URL for either default provider directly from the TV UI.</p>
    </td>
  </tr>
</table>

---

## Download DogeFootball

<div align="center">

### Latest Release: `v1.4`

<a href="https://github.com/datp1403/DogeFootball-Releases/releases/download/v1.4/DogeFootball-v1.4-arm32-release.apk"><img src="https://img.shields.io/badge/DOWNLOAD%20DOGEFOOTBALL-v1.4%20ARM32%20APK%20(10.42%20MiB)-16A34A?style=for-the-badge" alt="Download APK" /></a>
&nbsp;&nbsp;
<a href="https://github.com/datp1403/DogeFootball-Releases/releases"><img src="https://img.shields.io/badge/ALL%20RELEASES-GitHub%20Releases-1F2937?style=for-the-badge" alt="View All Releases" /></a>

</div>

<br />

| Info | Value |
|---|---|
| **Package** | `vn.dogefootball.tv` |
| **Platform** | Android TV |
| **Minimum Android** | `6.0 / API 23` |
| **Architecture** | `ARM32 / armeabi-v7a` |
| **Distribution** | APK (`DogeFootball-v1.4-arm32-release.apk`) |
| **Version** | `1.4` (`versionCode 29`) |
| **File Size** | `10,921,490 bytes` (`~10.42 MiB`) |
| **SHA-256** | [`1da042677bd470cab8afdbff1d419060266b2e03132994a13f18202d03e171f8`](checksums/SHA256SUMS.txt) |
| **Signing Certificate (SHA-256)** | `630b8865a1b01a216675fea14bab9d3fe13d7a264b4a13832c1bc53bad0e0b29` |

> [!TIP]
> You can verify the integrity of your downloaded APK against [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt) before transferring it to your TV.

---

## Installation Guide

Installing DogeFootball on an Android TV takes only a couple of minutes:

1. **Download the ARM32 APK** — Grab [`DogeFootball-v1.4-arm32-release.apk`](https://github.com/datp1403/DogeFootball-Releases/releases/download/v1.4/DogeFootball-v1.4-arm32-release.apk) from [GitHub Releases](https://github.com/datp1403/DogeFootball-Releases/releases) on your computer, phone, or TV browser.
2. **Transfer the APK to your Android TV** (if downloaded on PC/phone) — Copy it onto a FAT32/exFAT USB flash drive, or send it wirelessly using an app such as *Send Files to TV*.
3. **Open the APK file** — Use any file manager on your TV (e.g., *FX File Explorer*, *X-plore*, or your TV's built-in file manager) and select the `.apk` file.
4. **Allow installing from this source** — If Android TV prompts you, grant permission **only for that file manager / installer** to install unknown apps. *(Android 6.0 uses a toggle under **Settings → Security & restrictions**; turn it back off after installing if desired.)*
5. **Confirm Installation** — Press **Install** with your remote and wait a few seconds.
6. **Open DogeFootball** — Launch **DogeFootball** from your TV app row or **Apps** drawer.

For USB, ADB sideload, and SHA-256 verification steps, see the full [**INSTALL.md**](INSTALL.md).

<details>
<summary><strong>Troubleshooting Installation &amp; Runtime Errors</strong></summary>

- **Cannot install APK ("App not installed"):** Make sure the APK download finished cleanly by checking its SHA-256 against [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt), and verify your TV runs Android 6.0 (API 23) or higher.
- **Wrong CPU architecture (`ABI` mismatch):** This release targets `armeabi-v7a` (ARM32) and pure-Java/Kotlin TV devices. Devices that strictly reject 32-bit binaries on an `arm64`-only OS or pure `x86` systems without ARM translation may refuse installation.
- **Insufficient storage space:** Android TVs with 4–8 GB storage need extra free headroom during package extraction. Free at least **100–200 MB** in **Settings → Device Preferences → Storage**, then retry.
- **Signature / update conflict:** If a differently signed test build or older unofficial build of `vn.dogefootball.tv` is already installed, Android will block an in-place update. Uninstall the previous build first, then install this signed release APK.
- **App will not open or fails to load schedules:** Check your TV's Wi-Fi / Ethernet connection and system clock (incorrect year/date causes HTTPS certificate checks to fail). You can also switch between data sources or test offline **Demo Mode** inside **Settings**.

</details>

---

## Compatibility

| Platform | Status | Notes |
|---|---|---|
| **Android 6.0+** | Minimum target | `minSdkVersion 23`, `targetSdkVersion 34` |
| **ARM32 / `armeabi-v7a`** | Release APK | Primary release package (`vn.dogefootball.tv`, v1+v2 APK signature) |
| **Emulator API 23** | QA verified | Android 6.0, 1.5 GB RAM (`OMX.google.h264.decoder`) |
| **Emulator API 36** | QA verified | Android 16 compatibility & UI regression (`c2.goldfish.h264.decoder`) |
| **Sony Bravia ARM32** | ADB verified (remote pending) | Tested on Sony BRAVIA 4K UR3 (Android 10, `Mali-G71`, 20-min soak); physical remote validation pending |

> [!IMPORTANT]
> Smooth playback of **1080p50 / 1080p60** streams depends on each TV's hardware H.264 decoder (`MediaCodec`). On older or lower-power TVs where 1080p60 stutters, keep **Preferred Quality** on **Auto (up to 720p)** inside **Settings**.

---

## Changelog

### `v1.4` (2026-12-21)

- **Instant Detail → Home Back (`DetailOverlayHost`):** Preserves Home's `RenderNode` while skipping hidden Home draw calls when Match Details is open, removing hidden overdraw and slashing Back restoration spikes on Sony BRAVIA 4K UR3 (`uiMax 7.58 → 1.23 ms`, `drwMax 6.89 → 0.63 ms`, `P95 26 → 19 ms`, `P99 29 → 19 ms`).
- **Live Schedule Refresh During Streaming:** Native Media3 Player now continues refreshing match schedules every `5 min` (`2.5×` normal `2 min` cadence) on an isolated metadata HTTP lane, cancels cleanly on exit, and hands fresh data directly back to Home (verified across `675 s` continuous LIVE playback with `0` underruns).
- **Fade-Out Frosted-Glass `TopNavBar` & Smoothness Tuning:** Smooth bottom-feathered frosted-glass header with no divider line, paired with `BackdropRefreshPolicy` throttling/deduplication (`61%–75%` lower vertical `uiP95` and mixed workload jank `16.87% → 12.92%`).
- **Sharp Brand Logo, Launcher Banner & App Icon:** Density-matched Lanczos-3 brand assets (`mdpi` → `xxxhdpi`) with GPU mipmap/bilinear filtering across the top bar, startup splash, official-spec Android TV launcher banner (`320×180` at `xhdpi`) and icon (`144×144` at `xhdpi`), and a crisp `ARGB_8888` Settings banner (`672×378`).
- **Memory Leak Fixes & Lifecycle Hardening:** Fixed the `FrameLayout.mMatchParentChildren` Detail retention leak, tightened View/Drawable/Dialog/RecyclerPool cleanup, and verified via HPROF heap dumps (`MainActivity: 1`), 45-minute Sony soak, `502/502` unit tests, and `21/21` instrumentation suites on both API 23 and API 36.

### `v1.3` (2026-12-20)

- **Full-Bleed Hero & Synchronized Transitions:** Redesigned Home with edge-to-edge Hero banners, floating safe `TopNavBar` (scroll-up never clips row headers or focused cards), translucent-white Search/Refresh/Settings buttons matching the app theme, and synchronized 300 ms Hero transitions across artwork, text, status pills, CTA, and team crests.
- **Live Score & Match Clock:** Displays live scores and match periods/minutes from both native sources on Home, Live Matches cards, Schedule rows, Hero Banner, and a larger balanced scoreboard in Match Details (keeping the 2-minute auto-refresh cadence).
- **Custom Source URLs & Cleaner Settings:** Removed the legacy HTTPS JSON Feed option and added in-app HTTPS URL customization (with one-click default reset) for both default native providers.
- **Quick Hide Controls in Player:** Pressing **Up (`DPAD_UP`)** during live playback hides the Media3 control bar immediately.
- **Expanded Sharp League Cards & Accuracy Fixes:** Tightened competition matching so foreign/lower-tier leagues never inherit Ligue 1/Bundesliga artwork; added sharp `960×540` RGB cards with anti-aliased `ARGB_8888` decoding for **Coupe de France**, **Bundesliga 2**, **Thai League 1**, **Turkish Super League**, and **Netherlands Eredivisie**.
- **Smoother Navigation & Lifecycle:** Improved Home vertical scroll easing, Detail-to-Home Back speed, Hero auto-rotation recovery after exiting Live Player, and fixed Back focus return from card #5+.

### `v1.2` (2026-12-19)

- **Smoother TV UI & Transitions:** Eliminated full-screen offscreen alpha compositing during tab switches and Match Detail opens, reducing frame spikes and Graphics memory usage significantly on Android TV hardware.
- **Faster Match Detail Opening:** Removed redundant fallback background rasterization behind cached match banners while keeping full native sharpness.
- **Stable D-pad Focus & In-Place Home Updates:** Home schedule refreshes update rows in-place instead of rebuilding the screen — keeping focus locked on cards/Hero during live refreshes, keeping the selected option focused in Settings when switching sources, and clamping fast Left/Right holds cleanly inside rows.
- **Hero Quality & Symmetry:** Preserved native `1760×504 ARGB_8888` Hero artwork with off-main compositing, smooth 300 ms crossfades, and symmetric Left/Right D-pad scrolling.
- **Memory & Stability:** Verified with a 20-minute realistic usage soak on Sony BRAVIA 4K UR3 (ADB) plus full Emulator API 23 (`15/15`) and API 36 (`15/15`) regression suites.

### `v1.1` (2026-12-17)

- Hold Left or Right on the top bar to move between controls. Focus stops at Home or Settings, even when Refresh is hidden. Press Down to enter the page.
- Home rotates through up to eight recommendations every 6.5 seconds. Today and tomorrow in Vietnam take priority. Later dates fill empty slots. Returning to Home resumes at the current slot.
- Ga Vang 24h can show LIVE from 20 minutes before kickoff. Postponed and finished matches stay excluded. The label does not guarantee stream availability. ICU continues to use its own feed status.
- League name matching now handles more variations for artwork and ranking.

### `v1.0` (2026-12-17)

- **Official Release:** Promoted the verified `v1.0` (`versionCode 25`) ARM32 Android TV build as a public release.
- **100% Native Experience:** Removed WebView runtime and legacy web settings; streamlined Settings to native sources + Media3 quality control.
- **UI & D-pad Polish:** Improved Focus handoff & ownership across tabs, added aligned Match Detail margins, fixed Home league card Back navigation (returns directly to Home instead of jumping to the Leagues tab), and balanced the default pitch kickoff circle artwork.
- **Memory & Playback Hardening:** Reduced bitmap/decoder memory pressure on low-RAM Android 6.0 devices, enforced strict disk/memory image cache budgets, and improved TLS & offline LAN resilience.
- **Known Limitations:** Physical Sony Bravia ARM32 verification is still pending; external upstream streams may occasionally be unavailable or switch codecs depending on the match source.

Read full details in [**CHANGELOG.md**](CHANGELOG.md).

---

## FAQ

<details>
<summary><strong>1. Does DogeFootball run on Android TV?</strong></summary>

Yes. DogeFootball is designed specifically for **Android TV** (1920×1080 landscape layout, TV banner icon, leanback launcher support, and full D-pad remote control navigation).

</details>

<details>
<summary><strong>2. Will it work on an Android 6.0 TV?</strong></summary>

Yes. The minimum supported platform is **Android 6.0 (API 23)**, and the APK uses APK Signature Scheme **v1 + v2** for backward compatibility with Android 6.0 installers.

</details>

<details>
<summary><strong>3. Does it support ARM32 TVs?</strong></summary>

Yes. The release APK is built for **ARM32 (`armeabi-v7a`)** TVs and also works on 64-bit ARM Android TVs that include standard 32-bit compatibility support.

</details>

<details>
<summary><strong>4. Why won't the APK install on my TV?</strong></summary>

Common causes are: (1) unknown-app install permission was not granted to your file manager, (2) low free storage (< 200 MB), (3) an existing differently signed package with ID `vn.dogefootball.tv` is already installed, or (4) an incomplete download (verify with [`SHA256SUMS.txt`](checksums/SHA256SUMS.txt)).

</details>

<details>
<summary><strong>5. Why do some match streams fail to play or show unavailable?</strong></summary>

Live match feeds and stream URLs come from third-party sports providers configured in **Settings**. Matches that haven't started yet, geo-restricted links, or temporarily offline upstream servers can cause a stream to fail — try switching another stream source or data provider in **Settings**.

</details>

<details>
<summary><strong>6. Why can video stutter on some TVs?</strong></summary>

Older ARM32 TVs have hardware decoders with stricter resolution/frame-rate limits (for example max 1080p30 or 720p60). Open **Settings → Preferred Quality** and choose **Auto (up to 720p)** for smoother playback.

</details>

<details>
<summary><strong>7. How do I update to a newer version?</strong></summary>

Check the [**GitHub Releases**](https://github.com/datp1403/DogeFootball-Releases/releases) page, download the latest official APK signed by the same release key, and install it directly over your existing DogeFootball app (no need to uninstall when updating between official releases).

</details>

---

<div align="center">

**DogeFootball** · Android TV Application · Release Repository

<a href="https://github.com/datp1403/DogeFootball-Releases/releases">Releases</a>
&nbsp;&middot;&nbsp;
<a href="INSTALL.md">Installation Guide</a>
&nbsp;&middot;&nbsp;
<a href="CHANGELOG.md">Changelog</a>
&nbsp;&middot;&nbsp;
<a href="https://github.com/datp1403/DogeFootball-Releases/issues">Report an Issue</a>

</div>

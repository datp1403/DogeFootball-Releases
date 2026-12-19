# Changelog

All user-facing release notes for **DogeFootball (Android TV)** are documented here.

---

## [`v1.2`](https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.2) - 2026-12-19

Android TV ARM32, versionCode 27.

- **Smoother UI & Transitions:** Eliminated full-screen offscreen alpha compositing during tab switches and Match Detail opens, lowering frame spikes and Graphics memory usage on Android TV devices (Sony BRAVIA 4K UR3 ADB measurements: mixed workload P95 `25 → 18 ms`, P99 `105 → 48 ms`, RenderThread P95 `13.80 → 4.29 ms`).
- **Faster Match Detail Opening:** Removed redundant fallback background rasterization behind cached match banners while preserving full visual sharpness.
- **Consistent D-pad Focus & In-Place Home Updates:** Home schedule refreshes now update rows in-place instead of rebuilding the screen — preventing unwanted focus bounces on Hero/cards, keeping focus on the clicked source option in Settings, and clamping rapid Left/Right holds cleanly inside horizontal rows.
- **Full Hero Quality & Symmetry:** Preserved full `1760×504 ARGB_8888` Hero artwork with off-main compositing, smooth 300 ms crossfades, and symmetric Left/Right D-pad navigation.
- **Memory & Compatibility:** Verified via a 20-minute realistic usage soak on Sony BRAVIA 4K UR3 (ADB, no unbounded memory/View/Activity leaks) and full Emulator API 23 (`15/15`) and API 36 (`15/15`) regressions. Physical TV remote validation remains pending.
- **SHA-256:** `5a1347143072cd47014556d5fb7350f1cc9856d9ab778205464155ac92c8aae6` (`7,897,659 bytes`).

## [`v1.1`](https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.1) - 2026-12-17

Android TV ARM32, versionCode 26.

- Hold Left or Right on the top bar to move between controls. Focus stops at Home or Settings, even when Refresh is hidden. Press Down to enter the page.
- Home rotates through up to eight recommendations every 6.5 seconds. Today and tomorrow in Vietnam take priority. Later dates fill empty slots. Returning to Home resumes at the current slot.
- Ga Vang 24h can show LIVE from 20 minutes before kickoff. Postponed and finished matches stay excluded. The label does not guarantee stream availability. ICU continues to use its own feed status.
- League name matching now handles more variations for artwork and ranking.

## [`v1.0`](https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.0) — 2026-12-17

Official release of **DogeFootball 1.0 (`versionCode 25`)** for Android TV (`ARM32 / armeabi-v7a`, Android `6.0+`).

### Release Summary
- Promotes the `v1.0-rc.1` candidate build to official public release (`DogeFootball-v1.0-arm32-release.apk`, SHA-256 `24c2b71e5a910598fa6a9627105f65a6d81aa9954ca89d94a70f9f894b396c9f`).
- Includes all native Android TV experience upgrades, Media3 ExoPlayer controls, tournament cards, D-pad/Back navigation polish, and API 23/36 verification listed below.

---

## [`v1.0-rc.1`](https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.0-rc.1) — 2026-12-17 *(Pre-release)*

### Highlights
- **100% Native Android TV Experience:** Removed legacy WebView runtime and web-viewer settings; all browsing, match detail views, and video playback run natively for faster startup and lower memory usage.
- **Native Media3 Video Player:** Integrated Media3 ExoPlayer supporting HLS, DASH, and MP4 streams with D-pad playback controls (`Play/Pause`, `Quality`, `Back`).
- **Four Configurable Sources in Settings:**
  - *DogeFootball Native (`gavangtv.icu`)*
  - *Native Gà Vàng 24h*
  - *Custom HTTPS JSON Feed*
  - *Offline Demo Mode*
- **Tournament Artwork & Default Pitch Fallback:** Updated 2K brand logo/banner assets, expanded tournament background cards (including A-League, V.League 2, Carabao Cup matching improvements), and redesigned the fallback card graphic with a balanced center pitch circle.

### Fixes & Polishing
- **D-pad Navigation & Focus Ownership:** Fixed Home-opened league Back navigation so pressing **Back** returns directly to the **Home** row and restores focus instead of switching to the Leagues tab; stabilized focus restoration on Search clear, Detail Back, and disabled Play handoff.
- **Match Detail Alignment:** Aligned the Match Detail header, source panel, and related matches row flush with the Home horizontal rails.
- **Low-RAM & Network Reliability:** Improved bitmap/Surface memory cleanup across repeated Player and Detail transitions on 1.5 GB RAM Android 6.0 emulators, added LAN offline feed support, and hardened TLS compatibility for API 23+.

### Known Limitations
- **Physical TV Validation Pending:** Verified on Android Emulator API 23 (Android 6.0, 1.5 GB RAM) and API 36; physical **Sony Bravia ARM32** television validation has not yet been completed.
- **1080p50 / 1080p60 Streams:** High-frame-rate 1080p playback depends on the TV's hardware H.264 decoder. Use **Auto (up to 720p)** in Settings if your TV drops frames on 1080p60 streams.
- **APK Signing Scheme:** Signed with APK Signature Scheme **v1 + v2** for Android 6.0 compatibility.

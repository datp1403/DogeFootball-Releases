# DogeFootball — Android TV Installation Guide

This guide walks you through installing **DogeFootball** (`vn.dogefootball.tv`) on your Android TV or Google TV device.

---

## Requirements

- **Device:** Android TV / Google TV / Android TV Box
- **OS Version:** Android **6.0 (API 23)** or higher
- **CPU / ABI:** ARM32 (`armeabi-v7a`) or ARM64 with 32-bit compatibility
- **Free Storage:** At least **150–200 MB** free space recommended for extraction and artwork cache

---

## Method 1: Install via USB Flash Drive (Easiest)

1. On your computer, download **`DogeFootball-v1.0-rc.1-arm32-release.apk`** from [GitHub Releases](https://github.com/datp1403/DogeFootball-Releases/releases).
2. *(Optional but recommended)* Verify the file's SHA-256 checksum matches [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt):
   ```powershell
   # Windows PowerShell
   Get-FileHash .\DogeFootball-v1.0-rc.1-arm32-release.apk -Algorithm SHA256
   ```
   ```bash
   # macOS / Linux
   sha256sum -c checksums/SHA256SUMS.txt
   ```
3. Copy the `.apk` file to a USB flash drive and plug it into your Android TV.
4. Open a file manager app on your TV (for example **FX File Explorer** or **X-plore** from the Play Store) and select the `.apk` file on your USB drive.
5. When Android asks for permission to install apps from that file manager:
   - **Android 8.0+ / Google TV:** Allow **only for that specific file manager app** when prompted.
   - **Android 6.0 / 7.0:** Enable unknown sources temporarily in **Settings → Security & restrictions**, install DogeFootball, and you can turn the setting back off afterward.
6. Select **Install**, then **Open** once finished.

---

## Method 2: Wireless Transfer from Phone or PC

1. Install **Send Files to TV** on both your phone/PC and your Android TV (from Google Play).
2. Download the APK on your phone/PC from [GitHub Releases](https://github.com/datp1403/DogeFootball-Releases/releases).
3. Open **Send Files to TV** → **Receive** on your TV, and **Send** the `.apk` file from your phone/PC.
4. Open your TV's file manager, navigate to the `Downloads` folder, select the `.apk`, and press **Install**.

---

## Method 3: Install via ADB (Advanced Users)

If **Developer Options → USB / Network Debugging** is enabled on your TV:

```bash
adb connect <TV_IP_ADDRESS>:5555
adb install -r DogeFootball-v1.0-rc.1-arm32-release.apk
```

---

## Verifying Your Installed Signature

If you ever want to confirm an update matches the official signing key:

```bash
apksigner verify --print-certs DogeFootball-v1.0-rc.1-arm32-release.apk
```

Expected certificate SHA-256 digest:

```text
630b8865a1b01a216675fea14bab9d3fe13d7a264b4a13832c1bc53bad0e0b29
```

---

## Common Issues & Fixes

| Issue | Likely Cause | How to Fix |
|---|---|---|
| **App not installed** | Corrupted APK download or Android < 6.0 | Re-download APK and verify SHA-256 against [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt). |
| **App not installed (conflict)** | Different test/debug signature already installed | Uninstall the older `vn.dogefootball.tv` build first, then install this APK. |
| **Package parsing error** | File truncated during USB copy or unsupported OS version | Safely eject USB drive before unplugging; confirm Android 6.0+ (API 23+). |
| **Insufficient storage** | Low internal flash memory on older TVs | Free at least 200 MB in TV **Storage** settings and retry. |
| **Schedules fail to load** | TV clock wrong or network blocked | Check Wi-Fi/Ethernet and confirm your TV date/time is set automatically. |

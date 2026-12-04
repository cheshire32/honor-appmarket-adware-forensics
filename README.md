# Mobile Malware & Ad-Fraud Forensic Analysis: `com.niceteen.games.milliondeal`

## 1. Incident Overview
- **Date & Time:** 2026-12-04 03:41:40 (UTC+8 / MYT)
- **Target Device:** Honor X9c (MagicOS 10, Malaysia Region)
- **Malicious / Adware Package:** `com.niceteen.games.milliondeal` (Version 19.4, marketed as *"Million Deal"*)
- **Vector / Installer:** `com.hihonor.appmarket` (Silent background installation triggered despite all auto-update, pre-download, and recommendation toggles being disabled)

## 2. System-Level Forensic Artifacts (`ADB dumpsys`)
```text
versionName=19.4
installerPackageName=com.hihonor.appmarket
initiatingPackageName=com.hihonor.appmarket
originatingPackageName=null
firstInstallTime=2026-12-04 03:41:40
```

## 3. Sample SHA-256 Hashes

| File Name | Size | SHA-256 Checksum |
| :--- | :--- | :--- |
| `com.niceteen.games.milliondeal_base.apk` | 145 MB | `5c670b3e137d19ffe22fd5074d1d1618439d7b0b8e66a9bd436bc369b7226c24` |
| `com.niceteen.games.milliondeal_split_config.arm64_v8a.apk` | 38 MB | `785c8178479c3278d48de630227e9d29a901c91f3b5befcf9d436028bb67e722` |

- **Full 182MB Split-APK Sample Archive:** [Download via Google Drive]([https://drive.google.com/file/d/1zrDjgG7Ahh1mT65l3LwCVXI2hVvpe3p2/view?usp=drive_link]) (Archive Password: `infected`)

## 4. Reverse-Engineering & Infrastructure IOCs
- **True Developer Entity:** VGames Studio (`vgamestd.com`), operating under an alias package name (`com.niceteen.games.milliondeal`).
- **Command & Control / Cross-Promotion Endpoints:**
  - `https://vgamestd.com` -> Direct Origin IP: `103.90.227.17` (Ho Chi Minh City, Vietnam)
  - `https://pocketoffer.io` -> Offerwall / CPA monetization backend
  - `https://aliyuncs.com` -> Remote ad config hot-update (Singapore OSS)
- **Key Technical Indicators:**
  - **Unity Metadata Symbols:** `VGame_NativeAdmob`, `VGame_NativeAppLovin`, `Validating JWT tracking session...`
  - **Embedded Components:** Vuplex transparent `AndroidWebView`, dynamic DEX loading (`assets/audience_network.dex`), and 15+ ad-mediation SDKs (TradPlus cross-promotion, Mosspf device DNA fingerprinting, Bigo, PubNative).
  - **Attribution Permissions:** `com.huawei.appmarket.service.commondata.permission.GET_COMMON_DATA`, `BIND_GET_INSTALL_REFERRER_SERVICE`.

## 5. Mitigation Applied (Non-Root ADB Hardening)
```bash
adb uninstall --user 0 com.niceteen.games.milliondeal
adb shell cmd appops set com.hihonor.appmarket RUN_IN_BACKGROUND ignore
adb shell cmd appops set com.hihonor.appmarket RUN_ANY_IN_BACKGROUND ignore
```

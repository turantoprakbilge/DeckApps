# DeckApps — Free & Ad-Free Android Releases

Official public release hub for the **Deck Series** Android apps by **Turan Toprak Bilge**.
All apps are **100% free, ad-free, tracker-free, and local-first**.

- **Web Storefront & Direct Downloads:** https://turantoprakbilge.github.io/DeckApps/
- **GitHub Releases (All Signed APKs + SHA-256):** https://github.com/turantoprakbilge/DeckApps/releases/latest
- **In-App Auto-Update Manifest:** https://turantoprakbilge.github.io/DeckApps/versions.json
- **Auto-Updates via Obtainium:** Import [`obtainium-export.json`](https://turantoprakbilge.github.io/DeckApps/obtainium-export.json)

## Included Android Apps

| App | Package ID | Version | Description | Source | Privacy Policy |
|---|---|---|---|---|---|
| **CareerDeck** | `com.turantoprak.careerdeck` | `1.0.1` | Multi-ATS live job radar, English/German language filter & local application pipeline | Private | [Privacy](https://turantoprakbilge.github.io/DeckApps/privacy/careerdeck.html) |
| **DeutschDeck** | `com.turantoprak.deutschdeck` | `1.0.1` | Independent German B1 exam studio with offline German audio, mock exams & mistake ledger | [GitHub](https://github.com/turantoprakbilge/DeutschDeck) | [Privacy](https://turantoprakbilge.github.io/DeckApps/privacy/deutschdeck.html) |
| **SchnappDeck** | `com.turantoprak.schnappdeck` | `1.2.1` | German electronics deal radar, Idealo price checks, coupon/customs calculator & watchlist | Private | [Privacy](https://turantoprakbilge.github.io/DeckApps/privacy/schnappdeck.html) |
| **SignalDeck** | `com.turantoprak.signaldeck` | `1.0.1` | Live AI leaderboards (Artificial Analysis, LMArena), Pareto maps, tech news & market telemetry | [GitHub](https://github.com/turantoprakbilge/signaldeck) | [Privacy](https://turantoprakbilge.github.io/DeckApps/privacy/signaldeck.html) |
| **VitalDeck** | `com.turantoprak.vitaldeck` | `1.1.0` | Evidence-based recovery, sleep lab, HRV & training load analytics for Oppo Watch X3 / Health Connect | [GitHub](https://github.com/turantoprakbilge/VitalDeck) | [Privacy](https://turantoprakbilge.github.io/DeckApps/privacy/vitaldeck.html) |

## Release Pipeline

Every release is built, signed, verified with `apksigner`, hashed into `SHA256SUMS.txt`, and dual-published to both the app's own GitHub repo and this centralized **DeckApps** release hub via `release-deck-app.ps1`.

## APK Signature Verification

Every official release APK is signed with the same 4096-bit RSA release certificate:

- **SHA-256 Fingerprint:** `C9:96:D1:51:67:3F:B9:01:27:1D:2F:F8:3D:DD:F1:87:95:55:2E:86:08:BC:83:11:DF:41:DA:4A:90:88:AA:2A`
- **SHA-1 Fingerprint:** `39:69:44:14:45:50:BE:F9:DB:5E:75:AA:6F:0C:7F:44:83:83:00:CC`

# Morphe-AutoBuilds

Automated GitHub Actions pipeline that downloads, patches, and signs Android APKs using [Morphe](https://github.com) patches and publishes them directly to GitHub Releases (`latest`) for seamless tracking via [Obtainium](https://github.com).

> Forked from [RookieEnough/Morphe-AutoBuilds](https://github.com).

---

## 📦 Active Patched Apps

| App | Package Name | Patch Source | Architecture |
| :--- | :--- | :--- | :--- |
| **Quranify** | `com.quranify.app` *(verify)* | `hxreborn` | `universal` |
| **iLovePDF** | `com.ilovepdf.www` | `quwis` | `universal` |
| **Athan** | `com.athan` | `hxreborn` | `universal` |
| **ReadEra** | `org.readera` | `legendsciber` | `universal` |
| **Chess** | `com.chess` | `bearinmindcat` | `armeabi-v7a` |
| **Subway Surfers** | `com.kiloo.subwaysurf` | `byehi98` | `universal` |
| **Sonic Dash** | `com.sega.sonicdash` | `byehi98` | `universal` |
| **Traffic Racer** | `com.skgames.trafficracer` | `byehi98` | `universal` |
| **Busuu** | `com.busuu.android.enc` | `trimpsuz` | `universal` |

*(Note: Verify any custom package names against your `apps/` JSON files if needed).*

---

## 📲 How to Install & Auto-Update with Obtainium

1. **Uninstall any stock/Play Store version** of the app first (builds are signed with this repository's static `keystore/public.jks`; all future updates will install cleanly over each other).
2. Open **Obtainium** and tap **Add App**.
3. Enter the repository URL:
   ```text
   https://github.com
   ```
4. Configure the following settings:
   - **Track only latest release:** `ON`
   - **Use release asset's date/hash as version:** `ON`
   - **Filter Release Titles / Asset Links by Regular Expression:** Enter the exact app slug (e.g., `busuu`, `chess`, `quranify`, `subway-surfers`, etc.).
5. Tap **Add** and install the APK.

---

## ⚙️ Build Schedule & Automation

- **Daily Schedule:** Runs automatically every day at **6:00 AM UTC**.
- **On Push:** Automatically builds whenever `patch-config.json`, `apps/**`, or `sources/**` are updated.
- **Manual Trigger:** Can be run anytime via **Actions → Patch APKs → Run workflow**.
- **Release Target:** All signed APKs are uploaded to the [`latest`](https://github.com/releases/tag/latest) release tag.

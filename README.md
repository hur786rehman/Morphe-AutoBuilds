<div align="center">

# 🔧 Morphe AutoBuilds

[![Build Status](https://shields.io)](https://github.com)
[![Python Version](https://shields.io)](https://python.org)
[![License](https://shields.io)](LICENSE)

<p align="center">
  <strong>Automated Morphe Android APK Builds</strong><br>
  GitHub Actions Powered • Auto-Signed • Obtainium Ready
</p>

</div>

---

## 📱 Configured Apps

All builds are generated automatically via GitHub Actions, signed with the repository keystore (`keystore/public.jks`), and published to the [`latest`](https://github.com) release.

| App | Package Name | Patch Source | Obtainium Regex |
| :--- | :--- | :--- | :--- |
| **Quranify** | `com.mchutov.Quranify` | [`hxreborn/morphe-patches`](https://github.com) | `quranify` |
| **iLovePDF** | `com.ilovepdf.www` | [`hxreborn/morphe-patches`](https://github.com) | `ilovepdf` |
| **Athan** | `com.athan` | [`hxreborn/morphe-patches`](https://github.com) | `athan` |
| **ReadEra** | `org.readera` | [`hxreborn/morphe-patches`](https://github.com) | `readera` |
| **Chess.com** | `com.chess` | [`quwi26/Quwis-Patches`](https://github.com) | `chess` |
| **Subway Surfers** | `com.kiloo.subwaysurf` | [`legendsciber/morphe-patches`](https://github.com) | `subway-surfers` |
| **Nothing Launcher** | `com.nothing.launcher` | [`bearinmindcat/morphe-patches`](https://github.com) | `nothing-launcher` |
| **Samsung Notes** | `com.samsung.android.app.notes` | [`bearinmindcat/morphe-patches`](https://github.com) | `samsung-notes` |
| **One UI Home** | `com.sec.android.app.launcher` | [`bearinmindcat/morphe-patches`](https://github.com) | `one-ui-home` |
| **Sonic Dash** | `com.sega.sonicdash` | [`byehi98/okish-morphe-patches`](https://github.com) | `sonic-dash` |
| **Traffic Racer** | `com.skgames.trafficracer` | [`byehi98/okish-morphe-patches`](https://github.com) | `traffic-racer` |

---

## 📲 Tracking Updates with Obtainium

Add `https://github.com/hur786rehman/Morphe-AutoBuilds` in **Obtainium** once per app using these settings:

1. **Track only latest release:** `ON`
2. **Use release asset's date/hash as version** *(under Version Detection)*: `ON`
3. **Filter links by regex** *(under APK selection)*: Use the matching regex from the table above.

> **Note:** Uninstall any existing Play Store version of an app once before installing the patched APK. All future updates signed by this pipeline will install cleanly over it.

---

## 🔄 Build Schedule

* **Automatic on Edit:** Pushing changes to `patch-config.json`, `apps/**`, or `sources/**` triggers a new build immediately.
* **Daily Schedule:** Runs automatically every day at **06:00 UTC**.
* **Manual Trigger:** Can be started anytime under **Actions → Auto Build and Release Morphe → Run workflow**.

---

## ⚠️ Disclaimer

This repository contains no pre-compiled binaries or copyrighted media. All build workflows are automated for personal and educational use, forked from [`RookieEnough/Morphe-AutoBuilds`](https://github.com).

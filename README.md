<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="Chill+ dashboard" width="260">
</p>

<h1 align="center">Chill+</h1>

<p align="center">
  <b>A free, unofficial Android app for ENGEL Bluetooth fridge-freezers.</b><br>
  Reliable reconnects, every reading and control on one dark, simple screen.
</p>

<p align="center">
  <a href="https://github.com/JakeCoolnia/ChillPlus/releases/latest/download/ChillPlus.apk"><b>⬇️ Download ChillPlus.apk</b></a> ·
  <a href="https://jakecoolnia.github.io/ChillPlus/">Website</a> ·
  <a href="https://github.com/JakeCoolnia/ChillPlus-source">Source code</a>
</p>

<p align="center">
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Licence GPL-3.0" src="https://img.shields.io/badge/licence-GPL--3.0-blue">
  <img alt="Internet: updates only" src="https://img.shields.io/badge/internet-updates%20only-8BCEFF">
</p>

---

## ✨ What it does

- **Stays connected:** reconnects by itself after a drop, and resends any change the fridge didn't confirm.
- **Temperature at a glance:** big inside temperature, set-point with + and −, one-tap presets.
- **Battery aware:** live supply voltage, mains detection and the battery-protection cut-off in plain words.
- **Door and compressor:** see if the lid is open or the compressor is running. Alerts turn red.
- **All the settings:** power, °C/°F, battery protection, display brightness, buzzer.
- **Remembers your fridge:** opens straight into it, remembers its PIN, lets go of Bluetooth when you leave the app.
- **Updates itself:** tells you when a new version is out; one tap to install it.
- **Demo mode:** try everything with a simulated fridge before you're near yours.

## 📱 Install

1. On your phone, download **[ChillPlus.apk](https://github.com/JakeCoolnia/ChillPlus/releases/latest/download/ChillPlus.apk)**.
   Chrome warns *"File might be harmful"* for every app that isn't from the Play Store: tap **Download anyway**.
2. Open it from the download message or your Downloads folder, and allow your browser to **install unknown apps** if Android asks.
   If Google Play Protect says *"App scan recommended"* (Chill+ is new to it), tap **Scan app**, then **Install**.
3. **Close the ENGEL app** (the fridge talks to one phone at a time), open Chill+ and tap **Find my fridge**.
4. Stand near the fridge for the first connection. Its Bluetooth range is only a few metres.

**Updates:** Chill+ 0.3.2 and newer tells you when a new version is out. Tap **Update**, and the first time allow Chill+
to "install unknown apps". Each update is checked against GitHub's SHA-256, and Android only accepts updates signed with
the same key. Your settings are kept. (On 0.3.1, install 0.3.2 by hand once.)

**Check your download (optional):** each release lists the APK's SHA-256. In PowerShell: `Get-FileHash ChillPlus.apk`.

## 🧊 Which fridges work?

Chill+ speaks the same Bluetooth protocol as the official **ENGEL Fridge** app. It has been tested on an
**ENGEL MT45J**. Other ENGEL fridges that use that app (e.g. MT45F, MT60J) will most likely work but are untested.

| Feature (tested on MT45J) | Status |
|---|---|
| Inside temperature, set-point, voltage, battery protection | ✅ Works |
| Door open/closed, compressor running | ✅ Works |
| Power on/off, display brightness, buzzer | ✅ Works |
| PIN lock | ✅ Works |
| Changing the set temperature, °C/°F, battery protection | ⏳ Not tested yet |

Got a different model? Please [open an issue](https://github.com/JakeCoolnia/ChillPlus/issues) and say whether it worked.

## 🖼️ Screenshots

<p>
  <img src="docs/screenshots/connect.png" width="160" alt="Start">
  <img src="docs/screenshots/find.png" width="160" alt="Find your fridge">
  <img src="docs/screenshots/dashboard.png" width="160" alt="Dashboard">
  <img src="docs/screenshots/alerts.png" width="160" alt="Alerts">
  <img src="docs/screenshots/log.png" width="160" alt="Log">
</p>

<sub>Screenshots show the built-in demo fridge.</sub>

## 🛡️ Privacy

- **Bluetooth for your fridge.** Your fridge's readings never leave your phone.
- **Internet only for updates.** About once a day it asks GitHub whether there's a new version (GitHub sees your IP address, like any
  website visit), and downloads it if you tap Update. Nothing about you or your fridge is sent. Switch automatic checks off in
  **Log → Updates**.
- **No account, ads, analytics or tracking.**
- It keeps your fridge's name and Bluetooth address, its PIN once you've entered it, and whether you've allowed changes, on your phone only.
- Location permission is only requested on Android 11 and older, where Android requires it for Bluetooth scanning.

## ❓ FAQ

**It can't find my fridge.** Check the fridge is on, close the ENGEL app and stand within a few metres. If it still doesn't show, turn on *Show all Bluetooth devices* on the search screen.

**The download is stuck at 100%.** Some browsers (seen with Brave) can hang on app files. Download it in Chrome instead, or from the [release page](https://github.com/JakeCoolnia/ChillPlus/releases/latest).

**Is the PIN lock secure?** Not really: the fridge sends its PIN to any phone that connects, in the official app too. It stops casual changes only.

**iPhone?** Not at the moment, Android only.

## ⚠️ Unofficial app

Chill+ is an independent project. It is not made, endorsed or supported by ENGEL or by the makers of the official app.
ENGEL is a trademark of its owner. Use at your own risk: the app can change your fridge's settings, including switching it off.

## 📜 Licence and source

Chill+ is free software under the [GNU GPL-3.0](LICENSE). The source code, and a write-up of the fridge's Bluetooth protocol,
are at **[JakeCoolnia/ChillPlus-source](https://github.com/JakeCoolnia/ChillPlus-source)**.

<p align="center">
  <img src="docs/banner.svg" alt="Chill+ for ENGEL: a better app for your ENGEL fridge" width="100%">
</p>

<p align="center">
  <a href="https://github.com/JakeCoolnia/ChillPlus/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/JakeCoolnia/ChillPlus?style=for-the-badge&color=2b9be0&label=Latest"></a>
  <a href="https://github.com/JakeCoolnia/ChillPlus/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/JakeCoolnia/ChillPlus/total?style=for-the-badge&color=7fd8ff&labelColor=1d2333&label=Downloads"></a>
  <img alt="Android 8 or newer" src="https://img.shields.io/badge/Android-8%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white">
  <a href="LICENSE"><img alt="Licence: GPL-3.0" src="https://img.shields.io/badge/Licence-GPL--3.0-4caf50?style=for-the-badge"></a>
  <a href="https://github.com/JakeCoolnia/ChillPlus-source"><img alt="Source code" src="https://img.shields.io/badge/Source-Open-1d2333?style=for-the-badge&logo=github"></a>
</p>

<p align="center">
  <b>Chill+</b> is a free Android app for ENGEL Bluetooth fridge-freezers.<br>
  Every reading and control on one dark, simple screen, a connection that recovers by itself, and updates with one tap.
</p>

<p align="center">
  <a href="https://github.com/JakeCoolnia/ChillPlus/releases/latest/download/ChillPlus.apk"><img alt="Download ChillPlus.apk for Android" src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20%20Download%20for%20Android-2b9be0?style=for-the-badge"></a>
</p>

<p align="center">
  <img src="docs/showcase.gif" alt="A short tour of Chill+: the dashboard, alerts, finding your fridge and reconnecting by itself" width="92%">
</p>

> [!NOTE]
> All screenshots use Chill+'s built-in **demo fridge**. Names, addresses and readings are made up.

---

## 📑 Contents

- **[Highlights](#-highlights)**
- **[Get started](#-get-started)** · **[Which fridges work?](#-which-fridges-work)**
- **[A tour of Chill+](#-a-tour-of-chill)**: [Your fridge](#️-your-fridge) · [Connecting](#-connecting) · [Log and updates](#-log-and-updates)
- **[Privacy and security](#️-privacy-and-security)**
- **[FAQ](#-faq)**
- **[Licence and source code](#-licence-and-source-code)** · **[Unofficial app](#️-unofficial-app)**

---

## ✨ Highlights

<table>
  <tr>
    <td align="center" width="50%">🌡️ <b>Live temperature</b><br><sub>Inside temperature, set point and whether it's cooling</sub></td>
    <td align="center" width="50%">❄️ <b>One-tap presets</b><br><sub>Freezer −18°, Fridge 3° and Cool 8°, or exact with + and −</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%">📶 <b>Steady connection</b><br><sub>Signal bars, flags old readings, reconnects by itself and resends missed changes</sub></td>
    <td align="center" width="50%">🚪 <b>Door and compressor</b><br><sub>See if the lid is open or it's running. Problems turn red</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%">🔋 <b>Battery protection</b><br><sub>Live voltage, the battery's real level at rest, and the cut-off in plain words</sub></td>
    <td align="center" width="50%">🎛️ <b>All the settings</b><br><sub>Power, °C/°F, battery protection, brightness and buzzer</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%">🔒 <b>Safe by default</b><br><sub>A new fridge starts read-only until you allow changes</sub></td>
    <td align="center" width="50%">🔄 <b>Updates itself</b><br><sub>Tap Update. Each update is checked before it installs</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2">🧪 <b>Demo mode</b><br><sub>Try every screen with a simulated fridge first</sub></td>
  </tr>
</table>

Plus it remembers your fridge and opens straight into it, remembers its PIN, lets go of Bluetooth when you leave the app so the fridge is free for other phones, and works with TalkBack and large text.

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## 💻 Get started

1. On your phone, download **[ChillPlus.apk](https://github.com/JakeCoolnia/ChillPlus/releases/latest/download/ChillPlus.apk)**. Chrome warns *"File might be harmful"* for every app that isn't from the Play Store: tap **Download anyway**.
2. Open it from the download message or your Downloads folder, and allow your browser to **install unknown apps** if Android asks. If Google Play Protect says *"App scan recommended"* (Chill+ is new to it), tap **Scan app**, then **Install**.
3. **Close the ENGEL app** (the fridge talks to one phone at a time), open Chill+ and tap **Find my fridge**.
4. Stand near the fridge for the first connection. Its Bluetooth range is only a few metres.

**Want a look first?** Tap **Try the demo fridge** on the start screen to use every screen with a simulated fridge.

**Requirements:** Android 8.0 or newer with Bluetooth Low Energy, and an ENGEL Bluetooth fridge-freezer.

Found a bug, or tried it on another model? [Open an issue](https://github.com/JakeCoolnia/ChillPlus/issues).

### 🧊 Which fridges work?

Chill+ speaks the same Bluetooth protocol as the official **ENGEL Fridge** app. It has been tested on an **ENGEL MT45J**. Other ENGEL fridges that use that app, such as the MT45F and MT60J, will most likely work but haven't been tested yet.

| Feature (tested on the MT45J) | Status |
|---|---|
| Inside temperature, set point, voltage, battery protection | ✅ Works |
| Door open or closed, compressor running | ✅ Works |
| Power on and off, display brightness, buzzer | ✅ Works |
| PIN lock | ✅ Works |
| Changing the set temperature, °C/°F, battery protection | ⏳ Not tested yet |

Got a different model? Please [open an issue](https://github.com/JakeCoolnia/ChillPlus/issues) and say whether it worked.

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## 🧭 A tour of Chill+

Tap a screen below to see what it does.

### 🌡️ Your fridge

<details>
<summary><b>🌡️ Dashboard</b>: temperature, presets and status at a glance</summary>

<br>

<img src="screenshots/dashboard.png" alt="The Chill+ dashboard" width="200" align="right">

- **The inside temperature**, big, with whether the fridge is cooling right now
- **The set temperature** with **−** and **+**, and one-tap presets: **Freezer −18°**, **Fridge 3°** and **Cool 8°**
- **Compressor** running or idle, and the **door** open or closed
- **Power**: the supply voltage, and whether it's running on battery or mains. The voltage drops a little while the compressor runs, so Chill+ also shows the battery's real level from when it was last at rest
- **Battery protection**: the level, and the voltage it turns the fridge off at, in plain words
- **Settings** right below: power on and off, °C or °F, battery protection, display brightness and the buzzer
- **Sending…** shows under a change until the fridge confirms it

<br clear="right">
</details>

<details>
<summary><b>🔔 Alerts</b>: an open door or low battery turns red</summary>

<br>

<img src="screenshots/alerts.png" alt="The dashboard with the door open and low voltage" width="200" align="right">

Anything that needs you turns red, with a short line on what to do: a door left open (*Close it to save power*), or a supply voltage getting close to the battery protection cut-off.

<br clear="right">
</details>

### 📶 Connecting

<details>
<summary><b>🔍 Finding your fridge</b>: find it nearby, or try the demo</summary>

<br>

<p>
  <img src="screenshots/connect.png" alt="The start screen" width="200">
  <img src="screenshots/find.png" alt="Finding ENGEL fridges nearby" width="200">
</p>

- **Find my fridge** lists ENGEL fridges nearby, with their signal strength.
- Only ENGEL-style names (like MT45F or MT45J) are shown. If yours doesn't appear, turn on **Show all Bluetooth devices**.
- After the first time, Chill+ opens straight into your fridge.
- **Safe by default:** a fridge you've just added is read-only until you allow changes, so a tap can't change your fridge by surprise.
</details>

<details>
<summary><b>📶 Staying connected</b>: reconnects by itself after a drop</summary>

<br>

<img src="screenshots/reconnecting.png" alt="Chill+ reconnecting after the signal dropped" width="200" align="right">

ENGEL fridges have a short Bluetooth range, so the signal drops when you walk away. The top bar shows signal bars and how fresh the readings are (*live*, *25 s ago*), and Chill+ suggests moving closer when the signal gets weak. If the fridge stops sending updates, the readings dim so old values never pass for live ones. After a drop, Chill+ keeps showing the last readings, reconnects by itself when you're back, and resends any change the fridge didn't confirm. When you leave the app, it lets go of Bluetooth so the fridge is free for other phones.

<br clear="right">
</details>

### 📋 Log and updates

<details>
<summary><b>📋 Log and updates</b>: every reading, demo controls and update settings</summary>

<br>

<img src="screenshots/log.png" alt="The log screen with demo controls" width="200" align="right">

- **Last status**: every value the fridge reports, from power and voltage to its serial number and PCB temperature
- **Traffic**: the raw Bluetooth messages to and from the fridge, newest first
- **Share** the log for a bug report. The PIN is hidden automatically
- **Demo controls** (in demo mode): open the door, switch to mains or lock the simulated fridge with a PIN
- **Updates**: check for a new version, or turn automatic checks off. The update prompt lists what's new, and Chill+ shows it once more after updating

<br clear="right">
</details>

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## 🛡️ Privacy and security

**The short version:** Chill+ talks to your fridge over Bluetooth, and its readings never leave your phone. The only thing it does online is ask GitHub whether there's a new version.

### 🔌 The big picture

There's no Chill+ server and no account. Your phone talks straight to your fridge.

```mermaid
flowchart LR
  subgraph Phone["📱 Your phone"]
    App["❄️ Chill+"] --- Prefs[("💾 Your fridge's name,<br/>address and PIN")]
  end
  App <-->|"Bluetooth"| Fridge["🧊 Your ENGEL fridge"]
  App -.->|"update check, about once a day"| GH["🐙 GitHub Releases"]
```

### 🔑 What Chill+ asks for

| Permission | Why |
|---|---|
| **Nearby devices** (Bluetooth) | To find your fridge and talk to it. Chill+ tells Android it never uses Bluetooth to work out where you are |
| **Location** | Only on Android 11 and older, where Android needs it to scan for Bluetooth devices |
| **Internet** | Only to check GitHub for updates |
| **Install unknown apps** | Asked the first time Chill+ updates itself, so it can install the new version. On Android 17, choose **Always allow** |

### 🌐 What Chill+ connects to

| Service | Why | When |
|---|---|---|
| Your fridge | Readings and the changes you make | While Chill+ is open |
| GitHub | Checking for and downloading updates | About once a day, or when you check |

GitHub sees your IP address, like any website you visit. Nothing about you or your fridge is sent. There are **no ads, analytics or tracking**.

### 💾 What stays on your phone

Your fridge's name and Bluetooth address, its PIN once you've entered it, and whether you've allowed changes. Nothing else is kept, and none of it leaves your phone. A log you **Share** hides the PIN, but includes the fridge's Bluetooth address and your phone's make and model; remove them if you prefer.

### 🔄 Automatic updates

About once a day, Chill+ asks GitHub whether there's a newer version. If there is, tap **Update** and confirm in Android's prompt. Your fridge and settings are kept.

The first time, Android asks whether Chill+ may install apps. On Android 17, choose **Always allow** (*Ask every time* doesn't let the update through). If the install is blocked, the update prompt tells you what to change.

- Each update is checked against **GitHub's SHA-256** before it installs.
- Android only accepts an update **signed with the same key** as the app you have.
- Turn automatic checks off under **Log → Updates**. You can still check by hand there or on the start screen.

### 🔍 Check it yourself

- The full source, and a write-up of the fridge's Bluetooth protocol, are public at **[ChillPlus-source](https://github.com/JakeCoolnia/ChillPlus-source)**.
- Download Chill+ only from the [releases page](https://github.com/JakeCoolnia/ChillPlus/releases/latest). Each release lists the APK's **SHA-256**. To check a copy you downloaded on a PC, run this in PowerShell in that folder and check that the two match:

  ```powershell
  Get-FileHash ChillPlus.apk
  ```

  Upper or lower case doesn't matter. If they don't match, don't install it.
- **The honest limit:** the fridge's PIN lock isn't real security. The fridge sends its PIN to any phone that connects, in the official app too, so it only stops casual changes.

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## ❓ FAQ

<details>
<summary><b>Is Chill+ made by ENGEL?</b></summary>

No. Chill+ is an independent app. See the [notice below](#️-unofficial-app).
</details>

<details>
<summary><b>It can't find my fridge.</b></summary>

Check the fridge is on, close the ENGEL app (the fridge talks to one phone at a time) and stand within a few metres. If it still doesn't show, turn on **Show all Bluetooth devices** on the search screen.
</details>

<details>
<summary><b>The download is stuck at 100%.</b></summary>

Some browsers (we've seen it with Brave) can hang on app files. Download it in Chrome instead, or from the [release page](https://github.com/JakeCoolnia/ChillPlus/releases/latest).
</details>

<details>
<summary><b>Why does Android ask about unknown apps?</b></summary>

Chill+ isn't from the Play Store, so Android asks you to allow your browser to install it, and the first time Chill+ updates itself, to allow Chill+ too.

On Android 17 the page offers **Always allow** or **Ask every time**. Choose **Always allow**: with *Ask every time*, Chill+ can't install its update and takes you back to the update prompt, which shows what to choose. Android still asks you to confirm every update.
</details>

<details>
<summary><b>I'm on 0.3.1. How do I update?</b></summary>

Install the [latest version](https://github.com/JakeCoolnia/ChillPlus/releases/latest) by hand once. From 0.3.2 on, Chill+ updates itself.
</details>

<details>
<summary><b>Is there an iPhone version?</b></summary>

Not at the moment. Chill+ is Android only.
</details>

<details>
<summary><b>Does it cost anything?</b></summary>

No. Chill+ is free and open source under the GPL-3.0 licence.
</details>

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## 📜 Licence and source code

Chill+ is free software, licensed under the [GNU General Public License v3.0](LICENSE). You're free to use, study, share and change it, as long as any version you share stays under the same licence with its source code available. It comes with no warranty.

The full source, and a write-up of the fridge's Bluetooth protocol, are at **[JakeCoolnia/ChillPlus-source](https://github.com/JakeCoolnia/ChillPlus-source)**.

---

## ⚠️ Unofficial app

Chill+ is an independent project. It isn't made, endorsed or supported by ENGEL or by the makers of the official app. ENGEL is a trademark of its owner. Use it at your own risk: the app can change your fridge's settings, including switching it off.

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

<p align="center"><sub>Made by <a href="https://jclabs.pages.dev/">JC Labs</a> for ENGEL owners who'd rather be outdoors. · <a href="https://jclabs.pages.dev/chillplus/">Website</a></sub></p>

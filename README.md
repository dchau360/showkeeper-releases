<div align="center">

<img src="assets/icon.png" alt="ShowKeeper Logo" width="124" height="124" />

# ShowKeeper

### **All Your Movies, TV Shows, Smart TVs & Voice Assistants — In One Home Theater Hub.**

*Discover, track, stream, and cast effortlessly across **macOS**, **Android**, **Fire TV**, **Chromecast**, **Samsung & LG Smart TVs**, **Apple TV**, **Siri**, **Alexa**, and **Google Home**.*

<p>
  <a href="https://github.com/dchau360/showkeeper-releases/releases/latest">
    <img src="https://img.shields.io/badge/Release-v2.0.0-f5b935?style=for-the-badge" alt="Release v2.0.0" />
  </a>
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-111827?style=for-the-badge&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/Android-Phones%20%26%20TV-3DDC84?style=for-the-badge&logo=android&logoColor=111827" alt="Android" />
  <img src="https://img.shields.io/badge/Voice-Siri%20%7C%20Alexa%20%7C%20Google-2563EB?style=for-the-badge" alt="Voice Assistants" />
</p>

<p>
  <a href="https://github.com/dchau360/showkeeper-releases/releases/download/v2.0.0/ShowKeeper-2.0.0-mac-arm64.dmg">
    <img src="https://img.shields.io/badge/⬇_Download_for_macOS-Apple_Silicon_(.dmg)-f5b935?style=for-the-badge&logo=apple&logoColor=111827" alt="Download for macOS" />
  </a>
  &nbsp;
  <a href="https://github.com/dchau360/showkeeper-releases/releases/download/v2.0.0/ShowKeeper-2.0.0-android.apk">
    <img src="https://img.shields.io/badge/⬇_Download_for_Android-Universal_(.apk)-22c55e?style=for-the-badge&logo=android&logoColor=111827" alt="Download for Android" />
  </a>
</p>

<p>
  <a href="#-downloads"><strong>Downloads</strong></a> &nbsp;•&nbsp;
  <a href="#-why-showkeeper"><strong>Features</strong></a> &nbsp;•&nbsp;
  <a href="#-supported-tvs--devices"><strong>Supported TVs</strong></a> &nbsp;•&nbsp;
  <a href="#-voice-control"><strong>Voice Control</strong></a> &nbsp;•&nbsp;
  <a href="#-quick-setup-guide"><strong>Quick Setup</strong></a> &nbsp;•&nbsp;
  <a href="#-faq"><strong>FAQ</strong></a>
</p>

</div>

---

## ⬇ Downloads

| Platform | File | Notes | Direct Link |
| :--- | :--- | :--- | :--- |
| **macOS** *(Apple Silicon M1–M4)* | `ShowKeeper-2.0.0-mac-arm64.dmg` | Developer-ID signed Desktop Hub + Casting Engine + Voice Server | [**Download `.dmg` (118 MB)**](https://github.com/dchau360/showkeeper-releases/releases/download/v2.0.0/ShowKeeper-2.0.0-mac-arm64.dmg) |
| **Android** *(Phones, Tablets, Fire TV, SHIELD, Android TV)* | `ShowKeeper-2.0.0-android.apk` | Universal APK with built-in native **LibVLC** player | [**Download `.apk` (197 MB)**](https://github.com/dchau360/showkeeper-releases/releases/download/v2.0.0/ShowKeeper-2.0.0-android.apk) |
| **Smart TV / Fire TV Browser** | Built into ShowKeeper Desktop | 10-foot **D-pad remote UI** at `http://<MAC_IP>:8765/tv-screen` | *No install required* |
| **Phone Web Remote** *(iPhone & Android)* | Built into ShowKeeper Desktop | Full 4-tab remote at `http://<MAC_IP>:8765/tv` | *No install required* |

> 💡 **Want instant high-speed 4K cached streams?** Pair ShowKeeper with [**Real-Debrid**](http://real-debrid.com/?id=1263761) for buffer-free playback and full Cloud Library browsing.

---

## ✨ Why ShowKeeper?

ShowKeeper brings together the best parts of a modern media catalog, a universal Smart TV caster, a couch-friendly 10-foot TV browser app, and hands-free voice control — without locking you into one brand of TV.

<table>
<tr>
<td width="50%" valign="top">

### 🎬 Unified Media Hub & Tracking
- **Discover & Search:** Trending, popular, in-theaters, airing today, and top-rated catalogs with **English-first search** and 1-tap **All Languages** toggle.
- **Up Next & Trakt Sync:** Track watchlist items, TV shows in progress, watched episodes, and ratings with optional **Trakt** sync.
- **Resume Where You Left Off:** Syncs playback timestamps across Mobile, Desktop, and TV casts with progress bars, **Resume vs. Start Over**, and automatic end-credits clearing (>92%).
- **Flexible Sources:** Works with [**Real-Debrid**](http://real-debrid.com/?id=1263761) (OAuth, API token & Cloud torrents), **Stremio / HTTP add-ons**, **Wako JS plugins**, **Plex**, and **Jellyfin**.

</td>
<td width="50%" valign="top">

### 📺 Universal Smart TV Casting
- **Works With Almost Any TV:** Chromecast, Google TV, NVIDIA SHIELD, Amazon Fire TV, Samsung, LG, Sony, Roku, Xbox, and Apple TV / AirPlay 2.
- **TV-Only Discovery:** Automatically hides audio-only smart speakers (Google Home, Nest Mini, Sonos) so only video-capable TVs appear.
- **Zero-Loss FFmpeg Audio & Live HLS:** Automatically converts `AC3`, `DD+/EAC3`, `DTS`, `DTS-HD`, `TrueHD`, **AAC 5.1**, and multi-track `.mkv` files into Chromecast-safe stereo AAC with **0% video quality loss**.
- **Auto-English Audio & Subtitles:** Automatically selects English audio and **OpenSubtitles v3** captions with live **`-60s` to `+60s` CC Sync** and mid-playback track switching.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎮 10-Foot TV & Fire TV Remote UI
- Open `/tv-screen` in **Amazon Silk (Fire TV)**, **Samsung Tizen**, **LG webOS**, or any TV browser for a full couch-friendly app navigable with your **TV / Fire TV remote D-pad**.
- **5 Big-Screen Menus:** `Home` (Continue Watching, Up Next, Trending), `Discover`, `Search` (with on-screen A–Z TV keyboard & recent searches), `Library` (+ Real-Debrid Cloud), and `Phone & QR`.
- **Fullscreen Player OSD:** Skip `-15s` / `+30s`, Play/Pause, switch **Audio Tracks** & **Subtitles**, adjust **CC Sync**, or press **Back** to return to menus.
- **1-Tap Fire TV Auto-Launch:** Wake your Fire TV over Wi-Fi and launch directly into ShowKeeper from Desktop Settings or `/tv`.

</td>
<td width="50%" valign="top">

### 📱 4-Tab Phone Web Remote & Voice
- **Non-Interrupting Browsing:** Browse `Up Next`, `Discover`, `Search`, and `Library` on your phone **without interrupting the video currently playing on your TV**.
- **Synced Search & Voice History:** 1-tap recent chips so you never have to retype frequent titles or voice commands.
- **Apple Siri:** 1-tap Apple-signed shortcuts (`ShowKeeper Voice` & `ShowKeeper Lobby`) directly from `/siri`.
- **Amazon Alexa & Google Home:** Built-in guided Alexa wizard with **1-click public HTTPS tunnel**, plus Android Quick Cast PWA, Android HTTP Shortcuts, and **Home Assistant** YAML.

</td>
</tr>
</table>

---

## 📺 Supported TVs & Devices

| TV / Device | Connection Method | Live Subtitles & CC Sync | Surround / MKV Auto-Remux | Auto-Launch / Discovery |
| :--- | :---: | :---: | :---: | :---: |
| **Chromecast / Google TV / NVIDIA SHIELD** | Native Cast + Live HLS | ✅ | ✅ | Automatic (mDNS) |
| **Amazon Fire TV (Stick / Cube / TV)** | 1-Tap ADB Auto-Launch + Silk D-Pad UI *(or Kodi/AirReceiver)* | ✅ | ✅ | 1-Tap Wi-Fi Auto-Launch |
| **Samsung Smart TV (Tizen)** | DLNA / UPnP + Tizen Browser Auto-Launch | ✅ | ✅ | Automatic (SSDP + LAN Sweep) |
| **LG / Sony / Roku / Xbox** | DLNA / UPnP + `/tv-screen` D-Pad Browser | ✅ | ✅ | Automatic (SSDP + LAN Sweep) |
| **Apple TV / AirPlay 2 TVs** | Dedicated macOS AirPlay TV Window | ✅ | ✅ | 1-Click from Settings / Tray |
| **Any Smart TV or Computer Browser** | `http://<MAC_IP>:8765/tv-screen` | ✅ | ✅ | Registers Automatically |

---

## 🎙 Voice Control

Speak naturally with **Apple Siri**, **Amazon Alexa**, **Google Home**, **Home Assistant**, or the built-in command bar inside `/tv` and the mobile app:

| What You Want | Example Spoken Commands |
| :--- | :--- |
| **Play a TV Episode** | *"Play The Simpsons season 1 episode 1 on Master TV"* · *"Watch Breaking Bad s02e05 on SHIELD"* |
| **Play a Movie** | *"Play Dune Part Two on Fire TV"* · *"Cast Spider-Man to Living Room TV"* |
| **Search & Pick** | *"Search Batman"* → *"Pick number 2"* · *"Next page"* / *"More results"* |
| **Browse & Lobby** | *"Show trending movies"* · *"Open ShowKeeper on Master TV"* |
| **Playback Control** | *"Pause"* · *"Resume"* · *"Stop"* · *"Set volume to 50 on Master TV"* |

---

## 🚀 Quick Setup Guide

<details open>
<summary><strong>Step 1 — Install ShowKeeper Desktop (macOS) & Optional Companion Tools</strong></summary>

1. Download [**ShowKeeper-2.0.0-mac-arm64.dmg**](https://github.com/dchau360/showkeeper-releases/releases/download/v2.0.0/ShowKeeper-2.0.0-mac-arm64.dmg), open it, and drag **ShowKeeper.app** into **Applications**.
2. Launch **ShowKeeper** and allow **Local Network** access when macOS prompts (needed to discover TVs on your Wi-Fi).
3. *(Highly Recommended)* Install **FFmpeg** (for zero-loss surround/MKV/AAC 5.1 TV casting), **Cloudflare Tunnel** (for 1-click Alexa HTTPS), and **ADB** (for 1-tap Fire TV Auto-Launch):
   ```bash
   brew install ffmpeg cloudflared
   brew install --cask android-platform-tools
   ```

</details>

<details>
<summary><strong>Step 2 — Add TMDB, Real-Debrid, Trakt & Media Sources</strong></summary>

All keys and accounts are configured inside **ShowKeeper → Settings** and stored privately on your own machine:

1. **TMDB API Key *(Required)*:** Create a free account at [themoviedb.org](https://www.themoviedb.org/) → **Settings → API** → paste your v3 key into **ShowKeeper → Settings → TMDB**.
2. **Real-Debrid *(Recommended for cached 4K streams & Cloud Library)*:**
   - Need an account? Sign up here: [**real-debrid.com/?id=1263761**](http://real-debrid.com/?id=1263761)
   - In **ShowKeeper → Settings → Real-Debrid**, sign in with OAuth or paste your API token from `real-debrid.com/apitoken`.
3. **Add-ons & Personal Servers *(Optional)*:** Add **Stremio / HTTP add-on manifests** (such as Torrentio `[RD+]`), **Wako JS plugins**, **Plex**, **Jellyfin**, or **Trakt** in **Settings**.

</details>

<details>
<summary><strong>Step 3 — Pair Your Phone, Fire TV, or Smart TV</strong></summary>

- **Phone Web Remote (No App Needed):** Open **`http://<YOUR_MAC_IP>:8765/tv`** in Safari or Chrome on your phone (or scan the QR code in Desktop **Settings → Voice & Chromecast API**).
- **Android App:** Download [**ShowKeeper-2.0.0-android.apk**](https://github.com/dchau360/showkeeper-releases/releases/download/v2.0.0/ShowKeeper-2.0.0-android.apk), install it on your Android phone, tablet, Fire TV, or SHIELD, and pair via QR code in **Settings**.
- **Fire TV 1-Tap Auto-Launch:**
  1. On Fire TV, enable **Settings → My Fire TV → Developer Options → ADB Debugging = ON** *(tap **About → Fire TV** 7 times if Developer Options is hidden)*.
  2. In ShowKeeper Desktop **Settings**, click **Fire TV (Auto-Launch)** (or tap **`⚡ Shortcuts → 🔥 Launch Fire TV`** on `/tv`).
  3. Approve *"Always allow from this computer"* on your Fire TV screen once — Fire TV now wakes and opens directly into ShowKeeper's **D-pad remote TV menus**!
- **Any Smart TV Browser:** Open **`http://<YOUR_MAC_IP>:8765/tv-screen?name=Living+Room+TV`** in your TV's browser and navigate directly with your TV remote.

</details>

<details>
<summary><strong>Step 4 — Set Up Siri, Amazon Alexa, or Google Home</strong></summary>

- **Apple Siri:** Open **`http://<YOUR_MAC_IP>:8765/siri`** on your iPhone and tap **Add "ShowKeeper Voice v2.1" to Siri** — then say **"Hey Siri, ShowKeeper Voice"**.
- **Amazon Alexa:** In ShowKeeper Desktop **Settings → Amazon Alexa Setup**, click **Start HTTPS Tunnel**, paste the provided Interaction Model JSON and live HTTPS endpoint into the Alexa Developer Console, and enable Development testing.
- **Android & Google Home:** Open **`http://<YOUR_MAC_IP>:8765/android`** (for Quick Cast PWA & HTTP Shortcuts) or **`http://<YOUR_MAC_IP>:8765/google`** (for Google Home / Home Assistant).

</details>

---

## ❓ FAQ

<details>
<summary><strong>Why aren't my TVs showing up?</strong></summary>

1. Make sure your Mac and TV are on the same Wi-Fi/LAN subnet (not a guest network with client isolation).
2. On macOS, check **System Settings → Privacy & Security → Local Network → ShowKeeper = ON**.
3. Turn on Samsung/LG DLNA TVs (they don't answer discovery in deep standby) and tap **`Rescan TVs`**.

</details>

<details>
<summary><strong>A stream plays with no audio or stops on Chromecast — how do I fix it?</strong></summary>

Install **FFmpeg** (`brew install ffmpeg`) and restart ShowKeeper Desktop. ShowKeeper automatically detects `AC3`, `DD+`, `DTS`, `TrueHD`, **AAC 5.1**, and multi-track `.mkv` streams and remuxes only the audio into universal stereo AAC via live HLS with zero video quality loss.

</details>

<details>
<summary><strong>Subtitles are slightly early or late — can I sync them live?</strong></summary>

Yes! Adjust **CC Sync (`-60.0s` to `+60.0s`)** live from the `/tv` remote, mobile app, native VLC player, or the fullscreen TV Player OSD without restarting playback.

</details>

---

<div align="center">

**ShowKeeper v2.0.0** · Built for Movies, TV Shows & Every Screen in Your Home

[⬇ macOS Download](https://github.com/dchau360/showkeeper-releases/releases/download/v2.0.0/ShowKeeper-2.0.0-mac-arm64.dmg) &nbsp;•&nbsp; [⬇ Android APK](https://github.com/dchau360/showkeeper-releases/releases/download/v2.0.0/ShowKeeper-2.0.0-android.apk) &nbsp;•&nbsp; [All Releases](https://github.com/dchau360/showkeeper-releases/releases) &nbsp;•&nbsp; [Get Real-Debrid](http://real-debrid.com/?id=1263761)

</div>

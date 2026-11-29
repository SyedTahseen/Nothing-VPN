<p align="center">
  <img src="docs/banner.svg" alt="Nothing VPN banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/irexanon/V2ray/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/irexanon/V2ray?include_prereleases&style=for-the-badge&color=F60100&labelColor=0A0A0A"></a>
  <a href="https://github.com/irexanon/V2ray/actions/workflows/android-build.yml"><img alt="Build status" src="https://img.shields.io/github/actions/workflow/status/irexanon/V2ray/android-build.yml?style=for-the-badge&labelColor=0A0A0A&label=build"></a>
  <img alt="Android 7.0+" src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white&labelColor=0A0A0A">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white&labelColor=0A0A0A">
  <img alt="Powered by Xray-core" src="https://img.shields.io/badge/Powered%20by-Xray--core-0A0A0A?style=for-the-badge&labelColor=0A0A0A">
</p>

<p align="center">
  <a href="https://github.com/irexanon/V2ray/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/irexanon/V2ray?style=flat-square&labelColor=0A0A0A"></a>
  <a href="https://github.com/irexanon/V2ray/issues"><img alt="Issues" src="https://img.shields.io/github/issues/irexanon/V2ray?style=flat-square&labelColor=0A0A0A"></a>
  <a href="https://github.com/irexanon/V2ray/commits"><img alt="Last commit" src="https://img.shields.io/github/last-commit/irexanon/V2ray?style=flat-square&labelColor=0A0A0A"></a>
</p>

---

## 👋 What is Nothing VPN?

**Nothing VPN is a free, open-source VPN app for Android.**

A VPN sends your internet traffic through a secure tunnel to a server somewhere else. That helps you:

- 🔒 **Stay private** on public Wi-Fi (cafés, airports, hotels)
- 🌍 **Reach websites and apps** that are blocked where you live
- 🕵️ **Hide your real IP address** from the sites you visit

Nothing VPN is built on [Xray-core](https://github.com/XTLS/Xray-core), a modern engine that is designed to keep working even on networks that try to block VPNs. The app wraps it in a clean, minimal design with a dot-matrix look.

> 💡 **Good to know:** Nothing VPN is the *app*. You connect it to servers (see [How do I use it?](#-how-do-i-use-it)). It is not a paid VPN company and does not sell you a subscription.

---

## ✨ Features

**Easy to use**
- 🔘 **One-tap connect** from the main screen
- ⚡ **Fastest server** picks the best-performing server for you
- 🗺️ **World map** that shows where your servers are
- 📷 **Scan a QR code** to add a server in seconds
- 🧩 **Home-screen widget** and **quick-settings tile** to turn the VPN on or off without opening the app

**Works with the servers you already have**
- 📥 Paste a **subscription link** and the app loads all its servers
- 🔄 **Auto-updates** your subscriptions in the background
- ✏️ Add, edit, copy and delete servers yourself
- 🧪 **Latency test** to find which servers are alive and fast

**Privacy and control**
- 🛑 **Kill switch** – blocks internet if the VPN drops, so nothing leaks
- 🛡️ **NetShield** – blocks ads, trackers and malware (adult-content blocking is optional)
- 🔐 **Encrypted DNS** (DoH) and **custom DNS**
- 📱 **Split tunneling** – choose which apps use the VPN and which don't
- 🚫 **Block QUIC**, **IPv6 support**, **LAN access** and **MTU** options
- 📊 **Usage and history** – see how much data you used
- 🔁 **Auto-connect on boot**
- 🌗 **Light, dark and OLED-black** themes
- 🔓 **Root mode** (optional, for rooted phones)

**Supported server link types**

`VLESS` · `VMess` · `Trojan` · `Shadowsocks` · `Hysteria2` · `WireGuard` · `SOCKS`

---

## 📲 Download and install

1. Go to the **[Releases page](https://github.com/irexanon/V2ray/releases)**.
2. Download the latest **`.apk`** file:
   - **`arm64-v8a`** – most phones made after ~2017 (pick this if unsure)
   - **`armeabi-v7a`** – older 32-bit phones
   - **`universal`** – works on both, but the file is bigger
3. Open the file on your phone. If Android asks, allow **"Install from unknown sources"** for your browser or file manager.
4. Open **Nothing VPN**.

**Requirements:** Android 7.0 (API 24) or newer.

---

## 🚀 How do I use it?

You need at least one VPN server. There are a few easy ways to add one:

| Method | How |
| --- | --- |
| 🔗 **Subscription link** | Tap **Add**, paste the link your provider gave you. The app loads all the servers inside. |
| 📋 **Single server link** | Copy a link that starts with `vless://`, `vmess://`, `trojan://`, etc., then tap **Add → Paste from clipboard**. |
| 📷 **QR code** | Tap **Add → Scan QR code** and point the camera at it. |
| 📁 **File** | Tap **Add → Import from file** to load servers saved in a file. |

Then:

1. Pick a server (or leave it on **Fastest server**).
2. Tap **Connect**.
3. Android will ask for VPN permission the first time. Tap **OK**.

That's it. You're connected. 🎉

> ⚠️ **About free public servers:** the app can automatically load a public list of free servers to help you get started. Free servers run by strangers are convenient, but you can't know who runs them. **Don't use them for banking, passwords or anything sensitive.** For real privacy, use a server you trust or run yourself.

---

## ❓ Frequently asked questions

<details>
<summary><b>Is Nothing VPN really free?</b></summary>
<br>
Yes. The app is free and open source. Servers are separate: free public ones exist, or you can use servers from a provider you pay for.
</details>

<details>
<summary><b>Does it keep logs of what I do?</b></summary>
<br>
The app keeps your servers, subscriptions and settings only on your own device. It has no account system and no sign-up. Your servers' operators, however, are separate from the app, so their logging policy is up to them.
</details>

<details>
<summary><b>Why can't I connect?</b></summary>
<br>
Try these in order: run the <b>Latency test</b> and choose a server that responds, update your subscription, switch to another server, and turn off any other VPN app that is running.
</details>

<details>
<summary><b>What is the kill switch?</b></summary>
<br>
If the VPN disconnects by accident, the kill switch blocks your internet so your real IP address is never exposed. It uses Android's built-in "Always-on VPN" and "Block connections without VPN" settings, and the app guides you to them.
</details>

<details>
<summary><b>What is Root mode?</b></summary>
<br>
An advanced option for rooted phones. It sends traffic through the VPN using root instead of Android's VPN service, so there is no key icon. Per-app split tunneling is not available in this mode. It needs an extra file, see <a href="app/src/main/jniLibs/arm64-v8a/README.md">this note</a>.
</details>

<details>
<summary><b>Is there an iPhone version?</b></summary>
<br>
Not at the moment. Nothing VPN is Android only.
</details>

---

## 🛠️ For developers

**Tech stack:** Kotlin · Jetpack Compose · Room · Xray-core (via [AndroidLibXrayLite](https://github.com/2dust/AndroidLibXrayLite)) · Gradle (Kotlin DSL)

**Build it yourself**

```bash
# 1. Clone
git clone https://github.com/irexanon/V2ray.git
cd V2ray

# 2. (Optional) Build the world-map asset used by the server map
python3 scripts/build-map.py

# 3. Build a debug APK
./gradlew assembleDebug

# 4. Run the unit tests
./gradlew testDebugUnitTest
```

- You need **JDK 21** and the **Android SDK** (compile SDK 37).
- The first build downloads `libv2ray.aar` automatically.
- Debug builds target `arm64-v8a`. Release builds ship `armeabi-v7a` and `arm64-v8a`.
- Release signing uses the `KEYSTORE_PATH`, `STORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD` environment variables.

**Project layout**

```
app/src/main/java/com/nothing/vpn/
├── data/     Database, models, settings, subscriptions
├── vpn/      Tunnel service, widget, tile, parsers, auto-mode ranking
└── ui/       Compose screens, components, theme, world map
```

**Automatic builds and releases**

One workflow, [`.github/workflows/android.yml`](.github/workflows/android.yml), does everything:

- Every push and pull request is **tested and built** (arm64-v8a APK, armeabi-v7a APK, universal APK and AAB). Download the files straight from the run page, no unzipping needed.
- To **publish a release**, push a version tag:

  ```bash
  git tag v1.1
  git push origin v1.1
  ```

  Or open **Actions → Android → Run workflow** and type a version such as `v1.1`. The release gets all APKs, the AAB and a `SHA256SUMS.txt`.
- Tags like `v1.1`, `v1.2.3` or `v1.2-beta` work (a `-suffix` marks it as a pre-release). The tag becomes the app's version.

**Signing**

If you add these repository secrets (*Settings → Secrets and variables → Actions*), builds are signed with your release key. Without them, a debug key is used.

| Secret | What it is |
| --- | --- |
| `KEYSTORE_BASE64` | Your keystore file, encoded with `base64 -w0 release.jks` |
| `STORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias (default `upload`) |
| `KEY_PASSWORD` | Key password (default: same as store password) |

> Keep using the same key for every release. Android only lets people update an app if the new version is signed with the same key as the old one.

---

## 🤝 Contributing

Found a bug or have an idea? Contributions are welcome.

1. [Open an issue](https://github.com/irexanon/V2ray/issues) describing the problem or idea.
2. Fork the repo, make your change on a new branch.
3. Open a pull request.

---

## 🙏 Credits

- [Xray-core](https://github.com/XTLS/Xray-core) – the networking engine
- [AndroidLibXrayLite](https://github.com/2dust/AndroidLibXrayLite) – Android bindings for Xray
- [Natural Earth](https://www.naturalearthdata.com/) – country borders for the world map
- [Geist](https://vercel.com/font) and [Doto](https://fonts.google.com/specimen/Doto) fonts – licensed under the SIL Open Font License (see `app/fonts-licenses/`)

---

## ⚖️ Disclaimer

Nothing VPN is provided as-is, without warranty. You are responsible for using it legally and for following the laws and rules where you live. This project is not affiliated with Nothing Technology Limited or any phone manufacturer.

<p align="center">
  <sub>Made with ❤️ and a red dot.</sub>
</p>

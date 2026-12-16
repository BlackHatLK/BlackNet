<div align="center">

<img src="blacknet.png" alt="BlackNet Logo" width="96" />

# BlackNet

**A modern, privacy-first multi-protocol VPN client for Windows & Android + Browser Companion Extension — powered by `sing-box`.**

[![Release](https://img.shields.io/github/v/release/BlackHatLK/BlackNet?style=for-the-badge&color=EF4444)](https://github.com/BlackHatLK/BlackNet/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/BlackHatLK/BlackNet/total?style=for-the-badge&color=22C55E)](https://github.com/BlackHatLK/BlackNet/releases)
[![Stars](https://img.shields.io/github/stars/BlackHatLK/BlackNet?style=for-the-badge&color=F59E0B)](https://github.com/BlackHatLK/BlackNet/stargazers)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/BlackHatLK/BlackNet/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B%20(Universal%20APK)-3DDC84?style=for-the-badge&logo=android&logoColor=black)](https://github.com/BlackHatLK/BlackNet/releases/latest)

<br/>

<img src="docs/screenshots/dashboard.png" alt="BlackNet Dashboard" width="560" />

</div>

---

## Screenshots

### Windows Desktop App

#### Dedicated Dual-Layer Ad Blocker (99% Score Verified)
0ms DNS-level + Route-level ad, tracker, malware & telemetry blocking with 200,000+ `.srs` rules, live **Today / Weekly / Monthly / Total** counters, live blocked-domain feed, and 1-click **Whitelist** — protecting both your PC and phones connected via Hotspot or Phone Gateway Mode.

<p align="center">
  <img src="docs/screenshots/adblocker-ui.png" alt="BlackNet Dedicated Ad Blocker" width="92%" />
</p>

#### Browser Companion Extension (Edge / Chrome / Brave / Firefox)
Toggle **VPN / Direct / Block** per website (with instant PAC proxy mode), pause Ad Blocker per site with cosmetic ad hiding, block WebRTC IP leaks, and monitor live blocked ad counts right from your browser toolbar.

<p align="center">
  <img src="docs/screenshots/extension-showcase.png" alt="BlackNet Browser Companion Extension" width="92%" />
</p>

#### Visual Network Manager Pipeline & Cloudflare WARP Chain
Assign a **separate VPN config (or Direct)** and weight (`1x–4x`) to each active physical adapter (Wi-Fi, Ethernet, 4G/5G USB tethering), combine them via **Round-Robin / Weighted / Failover**, toggle the **Cloudflare WARP** shield to hide your server IP, and click **Apply** live without closing Settings.

<p align="center">
  <img src="docs/screenshots/network-manager.jpg" alt="BlackNet Visual Network Manager Pipeline" width="92%" />
</p>

#### Built-in Connection Test, Data Usage & Live Connections
<p align="center">
  <img src="docs/screenshots/connection-test.jpg" alt="BlackNet Connection Test" width="46%" />
  <img src="docs/screenshots/data-usage.jpg" alt="BlackNet Data Usage" width="46%" />
</p>
<p align="center">
  <img src="docs/screenshots/connections.jpg" alt="BlackNet Live Connections" width="92%" />
</p>

---

### Android App (`BlackNet-Android.apk` — Now Available!)

Native Kotlin + Jetpack Compose Android client with custom bundled typography (**Space Grotesk** + **JetBrains Mono**), **Dark / AMOLED / Light** themes, customizable accent colors & corner radius (`0–25 dp`), **Stream Graph & Pyramid Bars** live traffic charts, Camera QR scanner, QR config sharing, Cloudflare WARP chaining, Per-App Split Tunneling, Subscriptions, Connection Test, Data Usage, Live Connections, App Lock (PIN & Biometric), Quick Settings Tile, and Home Screen Widget.

<p align="center">
  <img src="docs/screenshots/android-appearance.jpg" alt="Android Appearance & Themes" width="19%" />
  <img src="docs/screenshots/android-warp.jpg" alt="Android WARP & Routing" width="19%" />
  <img src="docs/screenshots/android-speedtest.jpg" alt="Android Connection Test" width="19%" />
  <img src="docs/screenshots/android-usage.jpg" alt="Android Data Usage" width="19%" />
  <img src="docs/screenshots/android-connections.jpg" alt="Android Live Connections" width="19%" />
</p>

---

## Key Features

### Core VPN & Multi-Protocol Engine (Windows & Android)
- **7 Supported Protocols:** `VLESS` (TLS & Reality), `Trojan`, `VMess`, `Shadowsocks`, `Hysteria2`, `TUIC`, and `WireGuard`.
- **Flexible Imports & Mobile Sharing:** Clipboard paste, **Subscription URLs** (with auto-refresh), **Clash YAML / sing-box JSON**, **Camera / Screen QR Scanner**, full Config Editor (Form + Raw JSON), and **QR Code / Native Share** with automatic donor lock protection.
- **High-Throughput Tuning:** Jumbo local Wintun MTU (`9000`), `tcp_fast_open`, `udp_fragment`, DPI Bypass (`TLS Fragment`), and zero-GC pooled `WanBalancer` buffers.

### Visual Network Manager, WARP Chain & Multi-Hop
- **Node-and-Pipe Data Flow UI (Windows):** Live animated Bezier pipeline (`Adapters → Combiner → TUN / Proxy → WARP Shield → Internet + Public IP`) with per-adapter live Mbps.
- **3 Combiner Modes:** **Round-Robin** (1:1), **Weighted Round-Robin** (`1x–4x`), and **Failover** (primary + backup) with automatic dead-adapter skip.
- **1-Click Server → Cloudflare WARP Chain:** Built-in free Cloudflare WARP WireGuard generator + **Chain through WARP** (`Device → Your Server + SNI → Cloudflare WARP → Internet`) to hide your server IP behind Cloudflare.

### Dual-Layer Ad Blocker, Browser Companion & Phone Gateway
- **Dedicated Ad Blocker (99% Score):** 0ms DNS-level + Route-level blocking with 200,000+ `.srs` filter rules, live **Daily / Weekly / Monthly / Total** stats, live blocked-domain feed, and 1-click Whitelist.
- **Browser Companion Extension:** Per-website **VPN / Direct / Block**, per-site Ad Blocker pause + cosmetic ad hiding, WebRTC IP leak protection, and live PC sync over `127.0.0.1:9095`.
- **Phone Gateway Mode & Transparent Hotspot:** Share BlackNet PC's VPN with Android, iPhone, Smart TVs, and consoles on the **same Wi-Fi** (via LAN Transparent Gateway + DNS `:53`) or **Windows Mobile Hotspot** — zero proxy apps needed on the phone!

### GitHub Community Servers
- **Browse, Ping & Import:** Filter community-donated servers by protocol, country, tags, or donor, ping all at once, and import or **Import & Connect** in 1 tap.
- **Locked SNI-Only Configs (AES-256-GCM):** Donors can encrypt and hide server IP, password, and UUID while allowing users to edit **SNI only** (decrypted in memory and piped to `sing-box` via `stdin` — never written to disk).

### Modern Experience & Customization
- **Selectable Live Traffic Charts:** Switch between **Stream Graph**, **Pyramid Bars**, and **Smooth Line** with 5 color presets (**Ocean**, **Matrix**, **Cyber**, **Solar**, **Neon**) and independent Download/Upload color pickers.
- **Live Telemetry:** Real-time PING, Exit Country Flag, clickable **IPv4 / IPv6** toggle, glowing **WARP** badge, live **RAM Usage** monitor on Windows, and **About BlackNet** modal with live GitHub downloads & star count.
- **Extras:** Dark / AMOLED / Light themes, custom hex accents, Mini Floating Widget, Android Home Screen Widget & Quick Settings Tile, Global Hotkeys, Smart Wi-Fi, Scheduled Connect/Disconnect, App Lock (PIN / Biometric), Encrypted Backup & Restore, and 1-click **GitHub Auto-Updater**.

---

## Download & Quick Start

Head to the **[Latest Release](https://github.com/BlackHatLK/BlackNet/releases/latest)** and pick your build:

| Build | Platform | Size | Best For |
| :--- | :--- | :---: | :--- |
| **`BlackNet-Setup-1.2.0.exe`** | Windows x64 | ~67 MB | **Windows Installer** — Start Menu shortcut, clean uninstall & bundled Browser Extension. |
| **`BlackNet.exe`** *(Portable)* | Windows x64 | ~72 MB | **Standalone Single-File** — includes .NET 9 runtime. Double-click and run, **no install required**. |
| **`BlackNet-Lite.exe`** | Windows x64 | ~2.3 MB | **Framework-Dependent** — ultra-small executable for PCs with [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0). |
| **`BlackNet-Android.apk`** | Android 10+ | ~67 MB | **Universal Android APK** (`arm64-v8a` + `armeabi-v7a`) — works on all modern Android phones. |
| **`BlackNet-Browser-Extension.zip`** | Chrome / Edge / Brave / Firefox | ~28 KB | **Browser Companion Extension** — per-site VPN, Ad Blocker & WebRTC leak protection. |

### Getting Started (Windows)
1. Run **`BlackNet-Setup-1.2.0.exe`** or portable **`BlackNet.exe`** (Windows 10 / 11 64-bit).
2. Open **Settings → General** and click **Download / Update** under **sing-box Core** *(one-time setup)*.
3. Copy any supported VPN link and click **`+`** — or open **Settings → Community** — then click **Connect**!

### Getting Started (Android)
1. Download and install **`BlackNet-Android.apk`** (`sing-box` core is already bundled — zero extra downloads needed!).
2. Scan a QR code, paste a VPN link, or import a server from the **Community** tab.
3. Tap **Connect** and accept Android's VPN permission prompt!

---

## Platform Roadmap

| Platform | Status |
| :--- | :--- |
| **Windows (10 / 11 x64)** | Available Now ([Download Latest Release](https://github.com/BlackHatLK/BlackNet/releases/latest)) |
| **Android (10+ Universal APK)** | Available Now ([Download Latest Release](https://github.com/BlackHatLK/BlackNet/releases/latest)) |
| **Browser Extension (Edge / Chrome / Brave / Firefox)** | Available Now ([Download Latest Release](https://github.com/BlackHatLK/BlackNet/releases/latest)) |
| **Linux** | Coming Soon |

---

<div align="center">

Made with ❤️ by **[BlackHatLK](https://github.com/BlackHatLK)** · Powered by **[sing-box](https://github.com/SagerNet/sing-box)**

If you find **BlackNet** useful, please give the repo a **⭐ Star**!

</div>

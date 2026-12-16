<div align="center">

<img src="blacknet.png" alt="BlackNet Logo" width="96" />

# BlackNet

**A modern, portable, single-file Windows VPN client powered by `sing-box`.**

[![Release](https://img.shields.io/github/v/release/BlackHatLK/BlackNet?style=for-the-badge&color=EF4444)](https://github.com/BlackHatLK/BlackNet/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/BlackHatLK/BlackNet/total?style=for-the-badge&color=22C55E)](https://github.com/BlackHatLK/BlackNet/releases)
[![Stars](https://img.shields.io/github/stars/BlackHatLK/BlackNet?style=for-the-badge&color=F59E0B)](https://github.com/BlackHatLK/BlackNet/stargazers)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/BlackHatLK/BlackNet/releases)

<br/>

<img src="docs/screenshots/dashboard.png" alt="BlackNet Dashboard" width="560" />

</div>

---

## Screenshots

### Visual Network Manager Pipeline & Cloudflare WARP Chain
Assign a **separate VPN config (or Direct)** and weight (`1x–4x`) to each active physical adapter (Wi-Fi, Ethernet, 4G/5G USB tethering), combine them via **Round-Robin / Weighted / Failover**, toggle the **Cloudflare WARP** shield to hide your server IP, and click **Apply** live without closing Settings.

<p align="center">
  <img src="docs/screenshots/network-manager.jpg" alt="BlackNet Visual Network Manager Pipeline" width="92%" />
</p>

### Built-in Connection Test (Speed Test, Public IP, Geolocation & DNS Leak)
Measure real HTTP 204 Ping, Download & Upload speed, and inspect your exit **IPv4 / IPv6**, **Country & Flag**, **City / Region**, **ISP / ASN**, **WARP status**, and **DNS resolver** in one place.

<p align="center">
  <img src="docs/screenshots/connection-test.jpg" alt="BlackNet Connection Test" width="92%" />
</p>

### Data Usage Analytics & Connected LAN Users
Track daily & monthly bandwidth with interactive charts, per-config usage breakdowns, connected LAN/Hotspot device renaming, **per-device GB quotas with auto-block**, and CSV export.

<p align="center">
  <img src="docs/screenshots/data-usage.jpg" alt="BlackNet Data Usage" width="92%" />
</p>

### Live Active Connections Control
Inspect every live TCP/UDP connection in real time and switch any host to **VPN**, **Direct**, **Block**, or **Close** in 1 click.

<p align="center">
  <img src="docs/screenshots/connections.jpg" alt="BlackNet Live Connections" width="92%" />
</p>

---

## Key Features

### Core VPN & Multi-Protocol Engine
- **7 Supported Protocols:** `VLESS` (TLS & Reality), `Trojan`, `VMess`, `Shadowsocks`, `Hysteria2`, `TUIC`, and `WireGuard`.
- **Flexible Imports:** Paste links from clipboard, **Subscription URLs** (with auto-refresh), **Clash YAML / sing-box JSON** files, **Screen QR Scanner**, or export/share via **QR Code**.
- **High-Throughput Tuning:** Jumbo local Wintun MTU (`9000`), `tcp_fast_open`, `udp_fragment`, `gvisor`/`mixed` TUN stack, and zero-GC pooled `WanBalancer` buffers.

### Visual Network Manager, WARP Chain & Multi-Hop
- **Node-and-Pipe Data Flow UI:** Live animated Bezier pipeline (`Adapters → Combiner → TUN / Proxy → WARP Shield → Internet + Public IP`) with per-adapter live Mbps.
- **Per-Adapter Configs:** Bind different VPN servers (or Direct) to Wi-Fi, Ethernet, and 4G/5G USB adapters simultaneously.
- **3 Combiner Modes:** **Round-Robin** (1:1), **Weighted Round-Robin** (`1x–4x`), and **Failover** (primary + backup) with automatic dead-adapter skip.
- **1-Click Server → Cloudflare WARP Chain:** Built-in free Cloudflare WARP WireGuard generator + **Chain through WARP** (`PC → Your Server + SNI → Cloudflare WARP → Internet`) to hide your server IP behind Cloudflare.
- **Multi-Hop Proxy Chain:** Route traffic through a second relay server (`detour`) for extra privacy.

### GitHub Community Servers
- **Browse, Filter & Import:** Filter community-donated servers by country, tags (`Gaming`, `Netflix`, `1 Gbps`), or donor, ping individually or all at once, and import in 1 click.
- **Locked SNI-Only Configs (AES-256-GCM):** Donors can encrypt and hide server IP, password, and UUID while allowing users to edit **SNI only** (decrypted in memory and piped to `sing-box` via `stdin` — never written to disk).
- **1-Click SNI Presets:** Save and switch working SNIs instantly on both locked and normal configs.
- **Force Block Torrents:** Donors and users can reject BitTorrent / P2P traffic.

### Smart Ping, Routing, Privacy & Hotspot
- **Smarter Server Selection:** **Ping Selected**, **Ping All & Sort**, **Select Best**, **Real URL / SNI Test (HTTP 204)**, **★ Favorite / Pin Servers**, **Auto-Failover on Drop**, and **Auto-Connect Fastest on Launch**.
- **True Transparent VPN Hotspot:** Automatically bridges BlackNet's **TUN** adapter to Windows Mobile Hotspot (`192.168.137.1`) so phones, TVs, and laptops route through the VPN with **no proxy setup required**, plus **LAN Proxy Sharing** (`1-Tap Proxy QR`, `Wi-Fi Join QR`, optional auth, and **LAN Bandwidth Limiter in Mbps**).
- **Ad Blocker, Geo Rules & Split Tunneling:** Built-in Ad Blocker, BitTorrent Blocker, local `.srs` GeoIP/GeoSite downloader, Custom Rule Builder, and **Per-App Split Tunneling** with a live **Running Apps Picker**.
- **DNS & Leak Protection:** Cloudflare, Google, Quad9, AdGuard, OpenDNS, or Custom DoH/DoT, **FakeIP**, **Block IPv6**, **Kill Switch**, and **DNS Leak Check**.

### Modern Desktop Experience
- **Smooth Curved Live Traffic Graph:** Catmull-Rom Bezier curves, subtle grid background, gradient area fills, glowing tip dots, and 30 FPS easing animations.
- **Dashboard Status Bar:** Live PING, Exit Country Flag, clickable **IPv4 / IPv6** toggle, glowing **WARP** status icon, and **About BlackNet** modal with live GitHub downloads & star count.
- **Themed System Tray Menu:** Right-click tray menu adapts to your active Dark/Light/Accent theme with live status, exit IP, WARP state, session traffic, server switcher, and Quick Tools.
- **Extras:** Dark / Light / System Auto themes, custom hex accents, Mini Floating Widget, Global Hotkeys (`Ctrl+Alt+V` / `Ctrl+Alt+S`), Smart Wi-Fi, Scheduled Connect/Disconnect, App Lock PIN, No-UAC Launcher, Backup/Restore, and 1-click **GitHub Auto-Updater**.

---

## Download & Quick Start

Head to the **[Latest Release](https://github.com/BlackHatLK/BlackNet/releases/latest)** and pick your build:

| Build | Size | Best For |
| :--- | :---: | :--- |
| **`BlackNet.exe`** *(Recommended)* | ~75 MB | **Standalone (Self-Contained)** — includes .NET 9 runtime. Double-click and run with **no install required**. |
| **`BlackNet-Lite.exe`** | ~2.3 MB | **Framework-Dependent** — ultra-small executable for PCs that already have [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0). |

### Getting Started
1. Run **`BlackNet.exe`** (Windows 10 / 11 64-bit).
2. Open **Settings → General** and click **Download / Update** under **sing-box Core** *(one-time setup)*.
3. Copy any supported VPN link and click **`+`** in the top-left corner — or open **Settings → Community** to import a community server — then click the **Power** button!

---

## Platform Roadmap

| Platform | Status |
| :--- | :--- |
| **Windows (10 / 11 x64)** | Available Now ([Download Latest Release](https://github.com/BlackHatLK/BlackNet/releases/latest)) |
| **Android** | Coming Soon *(in active development)* |
| **Linux** | Coming Soon |

---

<div align="center">

Made with ❤️ by **[BlackHatLK](https://github.com/BlackHatLK)** · Powered by **[sing-box](https://github.com/SagerNet/sing-box)**

If you find **BlackNet** useful, please give the repo a **⭐ Star**!

</div>

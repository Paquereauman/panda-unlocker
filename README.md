<p align="center"><img src="docs/logo.png" width="110" alt="Panda Unlocker panda mascot"></p>

# Panda Unlocker — VPN client for Windows, macOS & Linux (Xray / sing-box)

**Panda Unlocker** is a fast, native **VPN client** for Windows, macOS and Linux, built on Xray-core and sing-box: paste a **VLESS Reality**, **Hysteria2**, **Trojan** or **Clash** link and connect in one click. It can send the whole computer through a **TUN** adapter, has a **kill switch**, keeps **China** sites direct and fast, and can chain a residential exit for a clean IP.

Formerly IP Unlocker. Runs on Windows 10/11, macOS 12+ (Apple Silicon and Intel) and Linux x86-64; interface in English, Chinese and French.

[![Latest release](https://img.shields.io/github/v/release/Paquereauman/panda-unlocker?label=latest&color=2ea44f)](https://github.com/Paquereauman/panda-unlocker/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Paquereauman/panda-unlocker/total?color=blue)](https://github.com/Paquereauman/panda-unlocker/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows)
![macOS](https://img.shields.io/badge/macOS-12%2B-000000?logo=apple)
![Linux](https://img.shields.io/badge/Linux-x86--64-FCC624?logo=linux&logoColor=black)

<p align="center">
  <img src="docs/screen-connected.png" width="250" alt="Panda Unlocker main screen, connected">
  <img src="docs/screen-servers.png" width="250" alt="Panda Unlocker server list with latency of each node">
  <img src="docs/screen-settings.png" width="250" alt="Panda Unlocker settings: direct sites, game mode, time zone">
</p>

## ⬇ Download

Always the latest version:

| Computer | Download |
|---|---|
| **Windows 10 / 11** | [⬇ Panda-Unlocker-Windows.exe](https://github.com/Paquereauman/panda-unlocker/releases/latest/download/Panda-Unlocker-Windows.exe) |
| **Mac M1, M2, M3, M4** (Apple Silicon) | [⬇ Panda-Unlocker-Mac-AppleSilicon.zip](https://github.com/Paquereauman/panda-unlocker/releases/latest/download/Panda-Unlocker-Mac-AppleSilicon.zip) |
| **Mac Intel** | [⬇ Panda-Unlocker-Mac-Intel.zip](https://github.com/Paquereauman/panda-unlocker/releases/latest/download/Panda-Unlocker-Mac-Intel.zip) |
| **Linux**: Ubuntu, Debian, Mint | [⬇ Panda-Unlocker-Linux.deb](https://github.com/Paquereauman/panda-unlocker/releases/latest/download/Panda-Unlocker-Linux.deb) |
| **Linux**: Fedora, Nobara, RHEL, openSUSE | [⬇ Panda-Unlocker-Linux.rpm](https://github.com/Paquereauman/panda-unlocker/releases/latest/download/Panda-Unlocker-Linux.rpm) |
| **Linux**: any distribution | [⬇ Panda-Unlocker-Linux.run](https://github.com/Paquereauman/panda-unlocker/releases/latest/download/Panda-Unlocker-Linux.run) |

**Which Mac?** Apple menu › About This Mac: "Chip Apple M…" = Apple Silicon, "Processor Intel" = Intel.

**Mac (macOS 15):** unzip, open Terminal, type `bash ` (with a space), drag the file *Installer IP Unlocker.command* into the window and press Enter (no password needed).

**Linux:** double-click the `.deb` or `.rpm`, or run `bash Panda-Unlocker-Linux.run` (remove: add `--uninstall`). x86-64 only. Not available on Linux yet: firewall kill switch, Wi-Fi login page detection, automatic time zone. Claude protection needs *Protect the whole computer*, and nothing is blocked once the app is closed.

**Already installed?** Settings › Updates › Check. The app also updates itself automatically.

All versions: [Releases](https://github.com/Paquereauman/panda-unlocker/releases)

## 🧭 How it works: 2 layers

<p align="center"><img src="docs/how-it-works.svg" alt="How Panda Unlocker works: TUN router, Chinese sites direct, layer 1 VPN node, layer 2 residential exit" width="775"></p>

- **Layer 1, the VPN node** — an encrypted tunnel (VLESS Reality, Hysteria2…). The app tests every node, uses the fastest one and keeps a standby node ready.
- **Layer 2, the residential exit** (optional) — traffic leaves the VPN node through a residential / ISP proxy, so websites see that address instead of the one of the VPN server. With *Protect my Claude account*, Claude is only allowed through this 2nd IP. No setup can guarantee that an account is never suspended.
- **Kill switch** — if layer 1 stops answering, foreign traffic is blocked instead of leaking your real IP (Windows: firewall rule; macOS and Linux: only while the app is running).
- **Direct lane** — Chinese sites never enter the tunnel, so they stay as fast as without a VPN.

## ✨ Features

### Connect

- **One-click connect** — paste a `vless://`, `vmess://`, `trojan://`, `ss://`, `hysteria2://`, `tuic://` or `anytls://` link, or import a **Clash / Mihomo YAML subscription**.
- **Fastest node, automatically** — every node is tested in the background; the app switches to a better one at a quiet moment and keeps a **standby node** ready. Dead links can be removed in one click, with undo.
- **Whole-computer VPN (TUN mode)** or **system proxy** mode.
- **Kill switch** — on Windows, a firewall rule blocks foreign traffic if the VPN drops (not when you turn it off yourself). On macOS and Linux, it is blocked only while the app is running.
- **Game mode** — games skip the VPN; works alongside UU, Leigod and Xunyou accelerators.
- **Share to phone** — QR code for v2rayNG, Hiddify or Streisand.

### Privacy & China

- **Chinese sites go direct (split tunneling)** — Bilibili, Douyin, iQiyi, Tencent Video, WeChat, Taobao, Baidu, DeepSeek, Doubao, Kimi… stay fast and keep their full Chinese catalogues.
- **Residential exit proxies** — chain a residential / ISP proxy after the VPN node for a clean exit IP (videos and P2P can skip it to save traffic).
- **Claude account protection** — Claude only goes through the VPN and a residential exit (2nd IP), and is blocked on servers in a region Anthropic does not serve; ChatGPT, Gemini and Google always go through the VPN too.
- **Ad & tracker blocking** in every app and browser.
- **Privacy hardening** — WebRTC leak protection, WebGL / GPU fingerprint hiding, time zone and browser language matched to the exit country, QUIC blocking.
- **Repair browsers** — one click fixes slow Chinese sites in Brave, Chrome and Edge (DNS and browser settings reset, tabs restored).

### App

- **Automatic updates**, start with the computer, light and native (no Electron).

## 🔌 Supported protocols

VLESS (Reality, Vision, XHTTP, WebSocket, gRPC) · VMess · Trojan · Shadowsocks · Hysteria2 · Hysteria · TUIC · AnyTLS · HTTP / SOCKS exit proxies · Clash subscriptions

Engines: [Xray-core](https://github.com/XTLS/Xray-core) and [sing-box](https://github.com/SagerNet/sing-box).

## ❓ FAQ

**What do I need?** A VPN server link or a Clash subscription (any provider), or the login and password of the account you were given.

**Does it work in China?** It is made for it: Reality and Hysteria2 servers usually get through, and Chinese sites stay direct and fast. Some school or company networks block more: try another server there.

**Windows SmartScreen shows a warning.** Click *More info › Run anyway*. The app needs administrator rights to create the TUN adapter.

**Can I use it like v2rayN, Clash Verge or Hiddify?** Yes: it reads the same links and Clash subscriptions, with automatic node selection and a kill switch built in.

---

<sub>Keywords: VPN client Windows, VPN Mac, Xray client, sing-box GUI, v2ray client, VLESS Reality client, Hysteria2 client, Clash subscription, TUN mode, kill switch, split tunneling China, bypass GFW, Claude in China, ChatGPT in China.</sub>

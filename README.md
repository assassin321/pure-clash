English | [简体中文](README.zh-CN.md)

<div align="center">
  <img src="assets/icons/app.svg" width="88" alt="Pure Clash icon" />
  <h1>Pure Clash</h1>
  <p>A lightweight native Mihomo desktop client built with Rust and Zed GPUI</p> 
</div>

A clean, fast native desktop client for [Mihomo](https://github.com/MetaCubeX/mihomo), designed for managing subscriptions, proxies, connections, and live traffic with minimal resource usage.

## Features

- **Profiles & subscriptions** — Built-in DIRECT default profile, URL subscriptions with scheduled auto-updates, local YAML import, custom ordering, and editing
- **Proxies & latency testing** — Grouped proxy selection, live Rule / Global / Direct switching, remembered mode and node choices, and per-node or per-group delay tests
- **Connections & traffic** — Live connection list with process, destination, proxy chain, rule, and traffic; close single or all connections; real-time speed overview
- **System proxy & TUN** — Independent system proxy and TUN switches, selectable TUN stacks (`mips`, `mixed`, `system`, `gvisor`), and automatic restoration of original proxy settings
- **Custom inbound listeners** — Extra `http`, `socks`, and `mixed` ports with independent routing modes and local-only (`127.0.0.1`) or LAN (`0.0.0.0`) access
- **Offline Geo databases** — Bundled `GeoSite.dat`, `GeoIP.dat`, and `Country.mmdb` ready offline, with one-click updates in Settings
- **In-app updates** — Automatic update checks, collapsible release notes for newer versions, and in-app download & installation
- **Desktop integration** — System tray (with a live traffic & mode-switch hover card on Windows), launch at login, close to tray, single instance, light/dark themes, and Chinese/English UI
- **Lightweight** — Native Rust/GPUI client typically using under 30 MB of RAM (excluding the Mihomo kernel)

## Support

Officially supported and verified environments: **Windows 10 (x64)**, **Windows 11 (x64)**, and **Linux GNOME (x64)**.

| Platform / Desktop | Status | Packages | Notes |
| --- | --- | --- | --- |
| Windows 10 (x64) | ✅ Supported & tested | NSIS installer / Portable ZIP | Full support, including the tray hover traffic card |
| Windows 11 (x64) | ✅ Supported & tested | NSIS installer / Portable ZIP | Full support, including the tray hover traffic card |
| Linux GNOME (x64) | ✅ Supported & tested | `.deb` / `.rpm` / `AppImage` | Wayland & X11 (tested on Fedora 44); tray requires an AppIndicator extension |
| Other Linux desktops (x64) | 🟡 Partial (untested) | `.deb` / `.rpm` / `AppImage` | System proxy adapted for Cinnamon / KDE Plasma; feedback is welcome |
| macOS | ❌ Not supported | — | Not yet implemented |

### Feature matrix

| Capability | Windows 10 / 11 (x64) | Linux GNOME (x64) |
| --- | --- | --- |
| Core, profiles, proxies, connections & traffic | ✅ | ✅ |
| System proxy & TUN mode | ✅ | ✅ |
| System tray | ✅ With hover traffic card | ✅ SNI (AppIndicator extension required) |
| Launch at login & single instance | ✅ | ✅ |
| In-app updates | ✅ NSIS / Portable ZIP | ✅ AppImage / `.deb` / `.rpm` |

## Download & Install

Download the latest release from [GitHub Releases](https://github.com/assassin321/pure-clash/releases). Every package bundles the Mihomo kernel and offline Geo databases, ready to use out of the box.

- **Windows installer (`*-setup.exe`)** — Per-user installation, no administrator rights required
- **Windows portable (`*-portable.zip`)** — Extract to any writable folder and run `pure-clash.exe`; config and data stay in the same folder
- **Linux (`.deb` / `.rpm`)** — Install with your system package manager
- **Linux (`AppImage`)** — Make executable (`chmod +x`) and run directly

## Development & Contributing

Requires Rust stable (`cargo run` launches directly with the bundled kernel). For packaging commands, architecture, security details, and contribution rules, see:

- [Architecture & Security Design](docs/pure-clash-architecture.md)
- [Contributing Guide](CONTRIBUTING.md)
- [AI Coding Guidelines](AGENTS.md) — vibe-coded issues and PRs are welcome

## Acknowledgments

- [Pure Clash](https://github.com/prime-zt/pure-clash/releases) A lightweight native Mihomo desktop client built with Rust and Zed GPUI
- [Zed](https://github.com/zed-industries/zed) / GPUI — native UI framework
- [Mihomo](https://github.com/MetaCubeX/mihomo) (MetaCubeX) — proxy kernel
- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) — Linux TUN and configuration reference
- [rust-i18n](https://github.com/longbridge/rust-i18n), [ksni](https://github.com/frostwind/ksni), [tray-icon](https://github.com/tauri-apps/tray-icon), and the open-source community

## License

Licensed under [GPL-3.0](LICENSE).

The bundled Mihomo kernel and MetaCubeX rule data are unmodified upstream GPL-3.0 assets distributed alongside their original licenses and notices. Pure Clash is not affiliated with or endorsed by MetaCubeX.

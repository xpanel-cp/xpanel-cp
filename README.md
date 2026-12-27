<div align="center">

<a href="https://github.com/xpanel-cp/x-net">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="X-NET: Advanced Network Management and Infrastructure Platform">
  </picture>
</a>

### Network Infrastructure, Simplified.

Run your VPN, proxy and SSH services on one server or many, and manage them all from a single self-hosted panel.

[![Latest release](https://img.shields.io/github/v/release/xpanel-cp/x-net?style=flat-square&label=release&labelColor=30363D&color=1677FF)](https://github.com/xpanel-cp/x-net/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/xpanel-cp/x-net/total?style=flat-square&label=downloads&labelColor=30363D&color=0891B2)](https://github.com/xpanel-cp/x-net/releases)
[![Stars](https://img.shields.io/github/stars/xpanel-cp/x-net?style=flat-square&label=stars&labelColor=30363D&color=8250DF)](https://github.com/xpanel-cp/x-net)

[**Install**](#install) &nbsp;·&nbsp; [**Capabilities**](#capabilities) &nbsp;·&nbsp; [**Architecture**](#architecture) &nbsp;·&nbsp; [**Protocols**](#protocols) &nbsp;·&nbsp; [**Support**](#support)

</div>

## Install

On a fresh Ubuntu or Debian server (`amd64`), as `root`:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xpanel-cp/x-net/main/install/xnet.sh)
```

The installer lets you pick a version and a role: **panel** for your main server, **agent** for every node you add later. Run it again to update; your settings and database are kept.

> [!TIP]
> Put the panel behind a domain with HTTPS before you use it in production. A plain `http://IP:PORT` address is not encrypted.

Full guide: [English](https://github.com/xpanel-cp/x-net/blob/main/README.en.md) · [فارسی](https://github.com/xpanel-cp/x-net/blob/main/README.md) · [Русский](https://github.com/xpanel-cp/x-net/blob/main/README.ru.md) · [中文](https://github.com/xpanel-cp/x-net/blob/main/README.zh.md)

## Capabilities

<table>
<tr>
<td width="50%" valign="top">
<br>
<img src="assets/icons/nodes.svg" width="28" height="28" alt="">

**Multi-node infrastructure**

Manage every server from one panel. Each node runs an agent, stays in sync with your configuration and reports its health in real time.

</td>
<td width="50%" valign="top">
<br>
<img src="assets/icons/access.svg" width="28" height="28" alt="">

**Security and access control**

Super Admin, Operator and Reseller roles, two-factor login, IP-based access policies, and signed requests between panel and nodes.

</td>
</tr>
<tr>
<td width="50%" valign="top">
<br>
<img src="assets/icons/routing.svg" width="28" height="28" alt="">

**Smart routing**

Send only the services you choose through Cloudflare WARP, with automatic fallback to a direct connection. Add GeoSite, GeoIP and ad-blocking rules where you need them.

</td>
<td width="50%" valign="top">
<br>
<img src="assets/icons/protocols.svg" width="28" height="28" alt="">

**Tunnels and reverse proxy**

SSH over TCP, TLS, WebSocket and SlowDNS, plus port forwarding. Publish a service from a machine that has no public IP.

</td>
</tr>
<tr>
<td width="50%" valign="top">
<br>
<img src="assets/icons/monitoring.svg" width="28" height="28" alt="">

**Traffic and sessions**

Per-user traffic accounting, quotas and expiry dates. Device limits apply across all nodes together, not to each node separately.

</td>
<td width="50%" valign="top">
<br>
<img src="assets/icons/automation.svg" width="28" height="28" alt="">

**Automation**

Cloudflare DNS IP rotation with health checks, scheduled backups to Telegram, and Let's Encrypt certificates issued from the panel.

</td>
</tr>
</table>

## Architecture

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img src="assets/architecture-light.svg" width="100%" alt="One panel server with a web panel, Go backend and Session Manager, connected to several agent nodes that run sing-box and SSH. Users connect to the nodes.">
</picture>
</p>

- **Blue, configuration:** the panel sends each node its settings in signed requests.
- **Violet, sessions:** nodes check with the Session Manager, so a user's limit holds on every server.
- **Cyan, traffic:** users connect directly to the nodes.

## Protocols

| Layer | Supported |
|:--|:--|
| **Core** | `VLESS` `VMess` `Trojan` `Shadowsocks` `Hysteria2` `TUIC` `WireGuard` `AnyTLS` `ShadowTLS` `NaiveProxy` |
| **Transport** | `TCP` `WebSocket` `gRPC` `HTTP/2` `HTTPUpgrade` `QUIC` |
| **Security** | `TLS` `Reality` |
| **SSH** | `Direct` `WebSocket` `WebSocket + TLS` `Stunnel` `SlowDNS` `Dropbear` `BadVPN/UDPGW` |

<details>
<summary><b>Built with</b></summary>
<br>

| Part | Technology |
|:--|:--|
| Proxy core | [sing-box](https://sing-box.sagernet.org) |
| Backend and agent | Go |
| Web panel | React, TypeScript, Tailwind CSS |
| Platform | Linux with systemd |
| Panel languages | English, فارسی, Русский, 中文 |

</details>

## Support

| I want to… | Go to |
|:--|:--|
| Report a bug or request a feature | [Issues](https://github.com/xpanel-cp/x-net/issues) |
| See what changed | [Release notes](https://github.com/xpanel-cp/x-net/releases) |
| Report a security problem privately | [Security policy](https://github.com/xpanel-cp/x-net/blob/main/SECURITY.md) |

A good bug report includes your X-NET version, your Linux distribution, the steps that cause the problem and the output of `journalctl -u xnet`. Remove passwords, keys and IP addresses first.

<div align="center">
<br>

If X-NET is useful to you, [give it a star](https://github.com/xpanel-cp/x-net).

<sub>© 2026 X-NET · Free to use under the <a href="https://github.com/xpanel-cp/x-net/blob/main/LICENSE">X-NET Software License</a></sub>

</div>

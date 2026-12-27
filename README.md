
<div align="center">

<img src="assets/xnet-banner.png" width="100%" alt="X-NET — Advanced Network Infrastructure Platform">

<br>

# X-NET

### Advanced Network Management & Infrastructure Platform

**Secure. Scalable. Intelligent.**

A unified platform for managing network infrastructure, distributed servers, connections, and advanced routing systems.

<br>

<a href="https://github.com/xpanel-cp/x-net">
  <img src="https://img.shields.io/badge/CORE%20PROJECT-X--NET-1677FF?style=for-the-badge&logo=github&logoColor=white" alt="Core Project">
</a>
<a href="https://github.com/xpanel-cp/x-net/releases/latest">
  <img src="https://img.shields.io/github/v/release/xpanel-cp/x-net?style=for-the-badge&label=LATEST%20RELEASE&color=8B5CF6" alt="Latest Release">
</a>
<a href="https://github.com/xpanel-cp/x-net/stargazers">
  <img src="https://img.shields.io/github/stars/xpanel-cp/x-net?style=for-the-badge&label=STARS&color=F59E0B" alt="GitHub Stars">
</a>

<br><br>

[**Explore Project**](https://github.com/xpanel-cp/x-net) ·
[**Latest Releases**](https://github.com/xpanel-cp/x-net/releases) ·
[**Report an Issue**](https://github.com/xpanel-cp/x-net/issues) ·
[**Organization**](https://github.com/xpanel-cp)

<br>

</div>

---

<div align="center">

## ENGINEERED FOR MODERN NETWORK INFRASTRUCTURE

</div>

X-NET is a modular network infrastructure management platform built to simplify the administration of modern server environments.

Combining centralized management, distributed agent architecture, advanced connection management, and intelligent network routing, X-NET provides administrators with a unified environment for controlling their infrastructure.

Our focus is on three fundamental principles:

<table>
<tr>
<td align="center" width="33%">
<br>
<strong>🔐 SECURITY</strong>
<br><br>
Secure infrastructure management and granular access control.
<br><br>
</td>
<td align="center" width="33%">
<br>
<strong>⚡ PERFORMANCE</strong>
<br><br>
Efficient resource utilization and optimized network operations.
<br><br>
</td>
<td align="center" width="33%">
<br>
<strong>🌐 SCALABILITY</strong>
<br><br>
Flexible architecture designed for distributed environments.
<br><br>
</td>
</tr>
</table>

---

## Platform Capabilities

A comprehensive collection of tools for infrastructure administration and network management.

<table>
<tr>
<td width="50%" valign="top">

### 🖥️ Infrastructure Management

- Centralized server administration
- Multi-node architecture
- Agent-based infrastructure
- Remote node management
- Server health monitoring
- Real-time status monitoring

</td>
<td width="50%" valign="top">

### 🛡️ Security & Access Control

- Role-Based Access Control (RBAC)
- Super Admin and Operator roles
- Reseller and agent permissions
- Connection restrictions
- IP-based access policies
- Automated security controls

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 🌐 Network & Protocol Management

- SSH connection management
- TCP and TLS transport
- WebSocket transport
- Dropbear SSH
- SlowDNS
- DNS-Based Reverse Proxy
- Port Forwarding

</td>
<td width="50%" valign="top">

### ⚡ Advanced Network Features

- Cloudflare WARP integration
- Application-based traffic routing
- DNS resolver strategies
- DNS over TCP
- Cloudflare DNS IP rotation
- Connection limits
- Traffic quotas and accounting

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 📊 Monitoring & Management

- Session management
- Traffic accounting
- Connection monitoring
- Usage restrictions
- Automated quota enforcement
- Infrastructure status tracking

</td>
<td width="50%" valign="top">

### 🔄 Automation & Control

- Centralized configuration
- Distributed agent operations
- Automated IP rotation
- Resolver health management
- Scheduled network operations
- Configurable connection policies

</td>
</tr>
</table>

---

## System Architecture

X-NET follows a modular architecture that separates centralized management from distributed infrastructure operations.

```mermaid
flowchart TB
    U["Administrator"] --> UI["X-NET Web Panel"]
    UI <--> API["Go Backend / REST API"]
    API <--> DB["Configuration & Data Layer"]
    API <--> SM["Session Manager"]

    SM <--> A1["Agent Node 01"]
    SM <--> A2["Agent Node 02"]
    SM <--> AN["Agent Node N"]

    A1 --> S1["Network Services"]
    A2 --> S2["Network Services"]
    AN --> SN["Network Services"]

    S1 --> P1["SSH / DNS / TCP / TLS"]
    S2 --> P2["SSH / DNS / TCP / TLS"]
    SN --> PN["SSH / DNS / TCP / TLS"]

    style UI fill:#172554,stroke:#3B82F6,color:#FFFFFF
    style API fill:#1E3A8A,stroke:#60A5FA,color:#FFFFFF
    style SM fill:#312E81,stroke:#818CF8,color:#FFFFFF
    style DB fill:#172554,stroke:#60A5FA,color:#FFFFFF
```

### Core Components

| Component | Responsibility |
|:---|:---|
| Web Panel | Centralized administration interface |
| Go Backend | Application logic and API services |
| Session Manager | Connection and session coordination |
| Agent | Remote infrastructure operations |
| Network Services | Protocol and tunneling services |

---

## Technology Stack

Built with modern technologies selected for performance, maintainability, and reliability.

<div align="center">

<img src="https://skillicons.dev/icons?i=go,react,ts,tailwind,linux,cloudflare,git,github&theme=dark" alt="Technology Stack">

<br><br>

![Go](https://img.shields.io/badge/Backend-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Linux](https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

---

## Core Repository

<div align="center">

<a href="https://github.com/xpanel-cp/x-net">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=xpanel-cp&repo=x-net&theme=github_dark&hide_border=true" alt="X-NET Core Repository">
</a>

<br>

[![Repository](https://img.shields.io/badge/VIEW_SOURCE_CODE-181717?style=for-the-badge&logo=github)](https://github.com/xpanel-cp/x-net)
[![Releases](https://img.shields.io/badge/RELEASE_HISTORY-2563EB?style=for-the-badge&logo=github)](https://github.com/xpanel-cp/x-net/releases)
[![Issues](https://img.shields.io/badge/ISSUE_TRACKER-7C3AED?style=for-the-badge&logo=github)](https://github.com/xpanel-cp/x-net/issues)

</div>

---

## Development Activity

Track the ongoing development of the X-NET core repository.

<div align="center">

![Last Commit](https://img.shields.io/github/last-commit/xpanel-cp/x-net?style=flat-square&label=Last%20Commit&color=2563EB)
![Commit Activity](https://img.shields.io/github/commit-activity/m/xpanel-cp/x-net?style=flat-square&label=Monthly%20Activity&color=8B5CF6)
![Contributors](https://img.shields.io/github/contributors/xpanel-cp/x-net?style=flat-square&label=Contributors&color=0891B2)
![Open Issues](https://img.shields.io/github/issues/xpanel-cp/x-net?style=flat-square&label=Open%20Issues&color=F59E0B)
![Forks](https://img.shields.io/github/forks/xpanel-cp/x-net?style=flat-square&label=Forks&color=64748B)

<br><br>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=xpanel-cp&repo=x-net&theme=github-compact&hide_border=true&area=true" width="100%" alt="X-NET Development Activity">

</div>

---

## Releases & Updates

X-NET is continuously evolving with new capabilities, performance improvements, and infrastructure management features.

<div align="center">

<a href="https://github.com/xpanel-cp/x-net/releases/latest">
  <img src="https://img.shields.io/github/v/release/xpanel-cp/x-net?style=for-the-badge&label=LATEST%20VERSION&color=2563EB" alt="Latest Version">
</a>

<a href="https://github.com/xpanel-cp/x-net/releases">
  <img src="https://img.shields.io/badge/VIEW-ALL%20RELEASES-8B5CF6?style=for-the-badge&logo=github" alt="All Releases">
</a>

<br><br>

**Stay updated with the latest improvements and announcements.**

</div>

---

## Documentation & Resources

Explore the project, access technical resources, and follow development.

<table>
<tr>
<td width="50%" valign="top">

### 📚 Project Resources

- [Main Repository](https://github.com/xpanel-cp/x-net)
- [Installation & Setup](https://github.com/xpanel-cp/x-net)
- [Release Notes](https://github.com/xpanel-cp/x-net/releases)
- [Source Code](https://github.com/xpanel-cp/x-net)

</td>
<td width="50%" valign="top">

### 💬 Community & Support

- [GitHub Organization](https://github.com/xpanel-cp)
- [Issue Tracker](https://github.com/xpanel-cp/x-net/issues)
- [Feature Requests](https://github.com/xpanel-cp/x-net/issues)
- [GitHub Discussions](https://github.com/xpanel-cp/x-net/discussions)

</td>
</tr>
</table>

---

## Contributing

We welcome technical feedback, bug reports, and contributions that help improve the X-NET ecosystem.

Before submitting a contribution:

1. Review the existing project structure.
2. Check existing issues and discussions.
3. Describe your proposed changes clearly.
4. Submit a pull request with relevant details and tests.

---

<div align="center">

<img src="assets/xnet-logo.png" width="100" alt="X-NET Logo">

# X-NET

### Network Infrastructure, Simplified.

**Built for Performance. Designed for Control.**

<br>

[GitHub Organization](https://github.com/xpanel-cp) ·
[Core Repository](https://github.com/xpanel-cp/x-net) ·
[Latest Release](https://github.com/xpanel-cp/x-net/releases/latest)

<br>

<sub>© X-NET Development Team</sub>

</div>

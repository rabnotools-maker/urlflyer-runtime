<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.png">
    <img src="assets/logo-light.png" alt="Url Flyer — Multi-Profile & Proxy Desktop Browser" width="400">
  </picture>
</p>

<h1 align="center">Url Flyer — Multi-Profile &amp; Proxy Desktop Browser</h1>

<p align="center">
  <strong>A fast, local-first multi-profile desktop browser for Windows with isolated Chromium 159 environments, native proxy routing, engine-level fingerprint controls, visual workflow automation, and team workspaces.</strong>
</p>

<p align="center">
  <a href="https://github.com/rabnotools-maker/urlflyer-runtime/releases"><img alt="Latest Release" src="https://img.shields.io/github/v/release/rabnotools-maker/urlflyer-runtime?style=flat-square&color=blue&label=Engine%20Release"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square">
  <img alt="Engine" src="https://img.shields.io/badge/Chromium-159.0.8154.59-4285F4?style=flat-square&logo=googlechrome&logoColor=white">
  <img alt="Local API" src="https://img.shields.io/badge/Local%20API-127.0.0.1%3A40325-10B981?style=flat-square">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#key-features">Features</a> ·
  <a href="#who-is-it-for">Use Cases</a> ·
  <a href="#automation--developer-api">API &amp; Automation</a> ·
  <a href="#runtime-packages--checksums">Runtime Packages</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## Overview

**Url Flyer** is a standalone desktop browser launcher built for professionals, agencies, QA engineers, and remote teams who need to run multiple independent browser sessions on a single computer without cross-account data leakage.

Unlike standard browsers where profiles share system-level signals or require manual proxy switching, **Url Flyer** pairs each profile with:
- Its own isolated Chromium user-data directory (cookies, localStorage, IndexedDB, cache, bookmarks, and extensions).
- Dedicated **HTTP / HTTPS / SOCKS5** proxy configuration with live connection diagnostics.
- Engine-level browser environment controls built directly into **Chromium 159**.
- Local-first storage with optional team synchronization and role-based workspace management.

---

## Key Features

### 1. Isolated Multi-Profile Management
- **Strict Session Isolation:** Profile A can never read cookies, sessions, history, or storage from Profile B.
- **Organization:** Group profiles using **Folders**, **Tags**, **Pinned shortcuts**, and smart **Views** (Running, No proxy, Recently used).
- **Profile Locking & Recovery:** Prevents accidental concurrent launches of the same profile and includes a **Trash** bin to restore deleted profiles safely.
- **Extensions & Bookmarks:** Assign Chrome extensions and import/manage bookmarks per profile.

### 2. Proxy Manager &amp; Leak Protection
- **Supported Protocols:** Native **HTTP**, **HTTPS**, and **SOCKS5** (including UDP/QUIC and WebRTC over SOCKS5).
- **Live Diagnostics:** Built-in proxy tester checks reachability, latency, public egress IP, and approximate geolocation.
- **Leak Alerts:** Automatically flags profiles running without a proxy (*Location leak* warning) before you launch sensitive sessions.

### 3. Engine-Level Fingerprint Controls
- **220+ Device Profiles:** Pre-configured desktop and mobile profiles with consistent hardware/software parameters.
- **Native Engine Controls:** Configure WebGL, WebGPU, Canvas, AudioContext, Client Hints, Fonts, Screen Resolution, Timezone, Language, and WebRTC behavior inside the Chromium runtime.
- **GPU Compatibility Check:** Validates host graphics capabilities to keep rendering smooth and consistent.

### 4. Automation &amp; Developer API
- **Visual Block Automation:** Build repeatable browser workflows and scheduled tasks without writing boilerplate code.
- **Local HTTP API (127.0.0.1:40325):** Create, start, stop, and inspect profiles programmatically with Bearer JWT authentication.
- **CDP &amp; Playwright Ready:** Connect Playwright, Puppeteer, or custom scripts directly to any running profile's Chrome DevTools Protocol (CDP) endpoint.
- **Built-in MCP Server:** Connect AI coding/automation assistants via the Model Context Protocol (MCP).

### 5. Team Workspaces &amp; Sync
- **Personal &amp; Team Spaces:** Switch seamlessly between personal profiles and shared team workspaces.
- **Role-Based Access:** Control member permissions, view active team sessions, and manage shared folders/trash.

---

## Who Is It For?

| User Group | How Url Flyer Helps |
| :--- | :--- |
| **E-Commerce &amp; Marketplace Sellers** | Keep multiple store accounts, seller dashboards, and regional storefronts cleanly separated. |
| **Digital Marketing &amp; Social Agencies** | Manage client ad accounts and social pages in dedicated folders with per-client proxies and notes. |
| **QA &amp; Localization Testers** | Test web apps across different timezones, languages, screen sizes, and geo-IP locations reproducibly. |
| **Automation &amp; Scraping Engineers** | Launch isolated Chromium 159 instances via Local API, CDP, or Playwright with full proxy routing. |

---

## Runtime Packages &amp; Checksums

This repository hosts the official **Url Flyer** runtime manifest ([\untime.json\](runtime.json)) and engine archives downloaded automatically by the **Url Flyer** desktop application on first launch.

| Archive | Purpose | MD5 Checksum | Download |
| :--- | :--- | :--- | :--- |
| \UrlFlyer-Windows.zip\ | Patched Chromium 159.0.8154.59 (Windows x64) | \b554a67f81aae749758d36dce428eb0\ | [Release Asset](https://github.com/rabnotools-maker/urlflyer-runtime/releases/download/engine-v1/UrlFlyer-Windows.zip) |
| \UrlFlyer-Fingerprints.zip\ | Bundled device fingerprint library | \5a9e0af99109f7004ef2449dba44f03\ | [Release Asset](https://github.com/rabnotools-maker/urlflyer-runtime/releases/download/engine-v1/UrlFlyer-Fingerprints.zip) |
| \UrlFlyer-Widevine-Win.zip\ | Widevine CDM media playback support (Windows) | \8852779330edb7ac2096e0d21dc3afb5\ | [Release Asset](https://github.com/rabnotools-maker/urlflyer-runtime/releases/download/engine-v1/UrlFlyer-Widevine-Win.zip) |

---

## System Requirements (Windows)

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Processor:** Dual-core x64 CPU (Quad-core or higher recommended for 5+ concurrent profiles)
- **Memory:** 4 GB RAM minimum (8 GB–16 GB+ recommended for heavy multi-profile workloads)
- **Storage:** 1 GB free disk space for Chromium runtime + per-profile browser data
- **Network:** Active internet connection for initial runtime download and proxy connectivity

---

## Security &amp; Privacy

- **Local-First Architecture:** Profiles, bookmarks, extensions, and settings remain stored locally on your machine unless you explicitly enable team sync.
- **No Mandatory Cloud Account:** Use **Url Flyer** in Personal mode completely offline/locally.
- **Transparent Network Routing:** Proxy tests display the real observed egress IP and latency directly from your configured proxy.

---

## FAQ

**Q: Does Url Flyer use my installed Google Chrome or Firefox?**  
No. Url Flyer downloads and runs its own dedicated **Chromium 159** runtime so your personal Chrome/Firefox data is never touched or mixed with your workspace profiles.

**Q: Do I need to manually download the .zip files from this repository?**  
No. When you run the **Url Flyer** desktop installer (\.exe\), it automatically fetches [\untime.json\](runtime.json) and downloads the required engine archives for your system.

**Q: Why is this runtime repository public?**  
Keeping the runtime manifest and release archives public allows the **Url Flyer** desktop application to download engine updates directly without requiring users to log into GitHub.
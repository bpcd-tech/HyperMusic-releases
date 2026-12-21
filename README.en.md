<div align="center">

<img src="assets/icon-rounded.png" width="112" alt="HyperMusic">

# HyperMusic

**Cross-platform local music library player** — modeled on Apple Music's interface and interactions

[简体中文](README.md) · **English**

<a href="../../releases"><img alt="Download" src="https://img.shields.io/badge/download-GitHub%20Releases-181717?style=flat-square&logo=github"></a>

<img alt="platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android%20%7C%20iOS%20%7C%20HarmonyOS-2f81f7?style=flat-square">
<img alt="languages" src="https://img.shields.io/badge/languages-12-2ea043?style=flat-square">

[Screenshots](#screenshots) · [Download](#download) · [Platforms & Packages](#platforms--packages) · [Install](#install) · [Verify](#verify) · [Release Process](#release-process) · [FAQ](#faq)

</div>

> ### About this repository
> This repository hosts **release artifacts only**: installers, SHA256 checksums and release notes.
> HyperMusic's source code is **not** hosted on GitHub. This repository contains no source code, build scripts or commit history.

---

## Screenshots

<p align="center">
  <img src="assets/screenshots/en/desktop.jpg" width="820" alt="HyperMusic desktop">
</p>

<p align="center"><sub>Desktop · Library home</sub></p>

<table align="center">
  <tr>
    <td align="center"><img src="assets/screenshots/en/mobile-music.jpg" width="180" alt="Mobile · Library"></td>
    <td align="center"><img src="assets/screenshots/en/mobile-artist-album.jpg" width="180" alt="Mobile · Artists & Albums"></td>
    <td align="center"><img src="assets/screenshots/en/mobile-playlist.jpg" width="180" alt="Mobile · Playlists"></td>
    <td align="center"><img src="assets/screenshots/en/mobile-nowplaying.jpg" width="180" alt="Mobile · Now Playing"></td>
  </tr>
  <tr>
    <td align="center"><sub>Library</sub></td>
    <td align="center"><sub>Artists &amp; Albums</sub></td>
    <td align="center"><sub>Playlists</sub></td>
    <td align="center"><sub>Now Playing</sub></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center"><img src="assets/screenshots/en/tablet.jpg" width="250" alt="HyperMusic tablet"></td>
    <td align="center"><img src="assets/screenshots/en/car.jpg" width="250" alt="HyperMusic car head unit"></td>
    <td align="center"><img src="assets/screenshots/en/tv.jpg" width="250" alt="HyperMusic TV"></td>
  </tr>
  <tr>
    <td align="center"><sub>Tablet</sub></td>
    <td align="center"><sub>Car head unit</sub></td>
    <td align="center"><sub>TV</sub></td>
  </tr>
</table>

<p align="center"><sub>Screenshots use the English UI. The app ships with 12 languages and follows the system language automatically.</sub></p>

---

## Download

All installers are published in **[GitHub Releases](../../releases)**:

- Latest release: [Releases](../../releases/latest)
- Each stable version has its own tag (`v<version>`) with every platform package attached;
- The website download buttons and the in-app update checker both point here.

For macOS, Linux and iOS builds and store listings, refer to the official download page.

## Platforms & Packages

| Platform | Filename | Notes |
| --- | --- | --- |
| Windows | `hyper_music-<version>-windows-x64.msix` | Windows 10 / 11 x64, MSIX package |
| Windows | `hyper_music-<version>-windows-setup.exe` | Windows 10 / 11 x64, setup wizard |
| Android phone | `hyper_music-mobile-<version>-arm64-v8a.apk` | Modern 64-bit devices, recommended |
| Android phone | `hyper_music-mobile-<version>-armeabi-v7a.apk` | Older 32-bit devices / some TV boxes |
| Android car | `hyper_music-car-<version>-<arch>.apk` | Landscape car layout, not interchangeable with the phone build |
| HarmonyOS | `hyper_music-<version>-ohos.hap` | HarmonyOS NEXT, AppGallery or sideload |

> Android builds are split by ABI — **make sure you pick the right one**. If unsure, choose `arm64-v8a`. A black screen or crash on launch usually means the wrong architecture.
> The car build and the phone build are separate flavors: the car build is tuned for landscape head units and cannot replace the phone build.

## Install

**Windows** — Run `setup.exe` and follow the wizard, or double-click the `.msix` package. If SmartScreen blocks the first launch, choose "More info → Run anyway".

**Android** — Allow installation from unknown sources and install the APK directly. Upgrading keeps your local music library and playback history.

**Android car** — Copy the APK to a USB drive or use the head unit's built-in installer. Some head units require developer mode or allow-listing third-party APKs.

**HarmonyOS** — Install from AppGallery, or open the `.hap` with the system browser or file manager for sideloading.

## Verify

Each GitHub Release lists the SHA-256 checksum of every attached package in its release notes. You can also verify a download locally:

```bash
# Linux / macOS
sha256sum hyper_music-*.msix

# Windows PowerShell
Get-FileHash .\hyper_music-*.msix -Algorithm SHA256
```

## Release Process

Every stable release is published under its own tag (`v<version>`) in [GitHub Releases](../../releases). The release includes all platform packages for that version; its notes provide a "platform × architecture" download table, SHA-256 checksums and the changes in that release. The website and the in-app update checker use these GitHub Release URLs.

## FAQ

**Why isn't the source code on GitHub?**
HyperMusic is distributed as closed-source software. This repository exists solely to deliver installers and keep them verifiable.

**Where do the website download buttons point?**
To the matching package in GitHub Releases. All platforms and older versions live in this repository's Releases.

**GitHub downloads are slow from my network — what can I do?**
GitHub Releases is the only distribution channel, and access from some networks may be slower than a local CDN. If a download is slow or interrupted, retry later or switch networks.

**How do I report an issue?**
Open an [Issue](../../issues) in this repository and include your platform, OS version, HyperMusic version and steps to reproduce. Attach logs for crashes.

---

<p align="center"><a href="README.md">简体中文 README</a></p>
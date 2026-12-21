<div align="center">

<img src="assets/icon-rounded.png" width="112" alt="HyperMusic">

# HyperMusic · 澎湃音乐

**跨平台本地音乐库播放器** — 以 Apple Music 的界面与交互为基准

<a href="https://dl.bpcd.tech/releases/r2-index.html"><img alt="国际线路" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-%E5%9B%BD%E9%99%85%E7%BA%BF%E8%B7%AF%20dl.bpcd.tech-4c8bf5?style=flat-square"></a>
<a href="https://dl.bpcd.site/releases/index.html"><img alt="国内线路" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-%E5%9B%BD%E5%86%85%E7%BA%BF%E8%B7%AF%20dl.bpcd.site-ff6b35?style=flat-square"></a>
<a href="../../releases"><img alt="Releases" src="https://img.shields.io/badge/releases-GitHub-181717?style=flat-square&logo=github"></a>

<img alt="platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android%20%7C%20iOS%20%7C%20HarmonyOS-2f81f7?style=flat-square">
<img alt="languages" src="https://img.shields.io/badge/languages-12-2ea043?style=flat-square">

[界面](#界面) · [下载](#下载) · [平台与安装包](#平台与安装包) · [安装](#安装) · [校验](#校验) · [版本发布](#版本发布) · [常见问题](#常见问题)

</div>

> ### 关于本仓库
> 这里**只存放发行产物**：安装包、SHA256 校验值、更新说明。
> HyperMusic 的源代码**不在 GitHub 上**，本仓库不包含任何源码、构建脚本或提交历史。

---

## 界面

<p align="center">
  <img src="assets/screenshots/desktop.jpg" width="820" alt="HyperMusic 桌面端">
</p>

<p align="center"><sub>桌面端 · 音乐库首页</sub></p>

<table align="center">
  <tr>
    <td align="center"><img src="assets/screenshots/mobile-music.jpg" width="180" alt="手机端 · 音乐库"></td>
    <td align="center"><img src="assets/screenshots/mobile-artist-album.jpg" width="180" alt="手机端 · 歌手与专辑"></td>
    <td align="center"><img src="assets/screenshots/mobile-playlist.jpg" width="180" alt="手机端 · 播放列表"></td>
    <td align="center"><img src="assets/screenshots/mobile-nowplaying.jpg" width="180" alt="手机端 · 正在播放"></td>
  </tr>
  <tr>
    <td align="center"><sub>音乐库</sub></td>
    <td align="center"><sub>歌手与专辑</sub></td>
    <td align="center"><sub>播放列表</sub></td>
    <td align="center"><sub>正在播放</sub></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center"><img src="assets/screenshots/tablet.jpg" width="250" alt="HyperMusic 平板端"></td>
    <td align="center"><img src="assets/screenshots/car.jpg" width="250" alt="HyperMusic 车机端"></td>
    <td align="center"><img src="assets/screenshots/tv.jpg" width="250" alt="HyperMusic TV 端"></td>
  </tr>
  <tr>
    <td align="center"><sub>平板端</sub></td>
    <td align="center"><sub>车机端</sub></td>
    <td align="center"><sub>TV 端</sub></td>
  </tr>
</table>

<p align="center"><sub>截图使用简体中文界面，应用内置 12 种语言，会跟随系统语言自动切换。</sub></p>

---

## 下载

| 线路 | 地址 | 适用 |
| --- | --- | --- |
| 🌍 国际 | <https://dl.bpcd.tech/releases/r2-index.html> | 海外网络（Cloudflare R2） |
| 🇨🇳 国内 | <https://dl.bpcd.site/releases/index.html> | 中国大陆网络（阿里云 OSS） |
| 🗄 归档 | [GitHub Releases](../../releases) | 历史版本与校验，下载速度不保证 |

三条线路的内容完全一致，逐字节可校验。国内访问请优先用国内线路。macOS、Linux、iOS 版本及商店入口请以官网下载页为准。

## 平台与安装包

| 平台 | 文件名 | 说明 |
| --- | --- | --- |
| Windows | `hyper_music-<版本>-windows-x64.msix` | Windows 10 / 11 x64，MSIX 安装包 |
| Windows | `hyper_music-<版本>-windows-setup.exe` | Windows 10 / 11 x64，安装向导 |
| Android 手机 | `hyper_music-mobile-<版本>-arm64-v8a.apk` | 主流 64 位机型，推荐 |
| Android 手机 | `hyper_music-mobile-<版本>-armeabi-v7a.apk` | 32 位老机型 / 部分电视盒子 |
| Android 车机 | `hyper_music-car-<版本>-<架构>.apk` | 车机横屏界面，与手机包不通用 |
| HarmonyOS | `hyper_music-<版本>-ohos.hap` | HarmonyOS NEXT，应用市场或侧载 |

> Android 包为分架构构建，**不要装错架构**：不确定就选 `arm64-v8a`；装完启动黑屏或闪退，多半是架构不符。
> 车机包与手机包是两个独立的 flavor，界面与交互针对横屏车机调优，不能互相替代。

## 安装

**Windows** — 运行 `setup.exe` 按向导完成安装，或双击 `.msix` 安装。首次启动若被 SmartScreen 拦截，选择「更多信息 → 仍要运行」。

**Android** — 允许「安装未知来源应用」后直接安装 APK。升级安装会保留本地音乐库与播放记录。

**Android 车机** — 通过 U 盘或车机自带的应用安装器安装。部分车机需在工程模式或白名单中放行第三方 APK。

**HarmonyOS** — 通过华为应用市场安装；侧载时使用系统浏览器或文件管理器打开 `.hap`。

## 校验

每个版本目录下都附有 `SHA256SUMS.txt`，下载后可逐字节核对：

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt

# Windows PowerShell
Get-FileHash .\hyper_music-*.msix -Algorithm SHA256
```

清单同时以 JSON 形式发布：`manifest.json`（国内线路）与 `r2-manifest.json`（国际线路），可直接接入自动更新。

## 版本发布

每个正式版本在 [GitHub Releases](../../releases) 建立独立 tag（`v<版本号>`），附件包含该版本所有平台的安装包；Release 正文会提供「平台 × 架构」下载表与本版本更新内容，便于按设备选择正确安装包。

## 常见问题

**为什么 GitHub 上没有源码？**
HyperMusic 以闭源方式分发。本仓库只承担「把安装包送到用户手上并保证可校验」这一件事。

**三条线路的包是同一个文件吗？**
是。同一版本在三处发布的文件大小与 SHA256 完全一致，任意一条线路下载的包可以互相校验。

**Release 和下载站会同时更新吗？**
下载站是主发布通道，GitHub Releases 作为归档镜像同步；极少数情况下存在小时级延迟，以 `manifest.json` 中的版本号为准。

**发现问题怎么反馈？**
在本仓库开 [Issue](../../issues)，请附上：平台与系统版本、HyperMusic 版本号、复现步骤。涉及崩溃请附日志。

---

<details>
<summary><b>English</b></summary>

**HyperMusic** is a cross-platform local music library player with an Apple Music–style interface, available for Windows, macOS, Linux, Android, iOS and HarmonyOS (including Android-based car head units and TV layouts). The UI ships with 12 languages and follows the system language automatically.

This repository hosts **release artifacts only** — installers, checksums and release notes. The source code is not published on GitHub.

- Download: [International (R2)](https://dl.bpcd.tech/releases/r2-index.html) · [China (OSS)](https://dl.bpcd.site/releases/index.html) · [GitHub Releases](../../releases)
- Verify each download against `SHA256SUMS.txt` in the matching release folder or the checksums attached to each GitHub Release.
- Found a problem? Open an [Issue](../../issues) with your platform, system version, HyperMusic version and steps to reproduce.

</details>
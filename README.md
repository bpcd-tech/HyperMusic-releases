<div align="center">

<img src="assets/icon-rounded.png" width="112" alt="HyperMusic">

# HyperMusic · 澎湃音乐

**跨平台本地音乐库播放器** — 以 Apple Music 的界面与交互为基准

<a href="https://dl.bpcd.tech/releases/r2-index.html"><img alt="国际线路" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-%E5%9B%BD%E9%99%85%E7%BA%BF%E8%B7%AF%20dl.bpcd.tech-4c8bf5?style=flat-square"></a>
<a href="https://dl.bpcd.site/releases/index.html"><img alt="国内线路" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-%E5%9B%BD%E5%86%85%E7%BA%BF%E8%B7%AF%20dl.bpcd.site-ff6b35?style=flat-square"></a>
<a href="../../releases"><img alt="Release" src="https://img.shields.io/github/v/release/bpcd-tech/HyperMusic-releases?include_prereleases&label=release&style=flat-square"></a>

</div>

> ### 关于本仓库
> 这里**只存放发行产物**：安装包、SHA256 校验值、更新说明。
> HyperMusic 的源代码**不在 GitHub 上**，本仓库不包含任何源码、构建脚本或提交历史。

---

## 下载

| 线路 | 地址 | 适用 |
| --- | --- | --- |
| 🌍 国际 | <https://dl.bpcd.tech/releases/r2-index.html> | 海外网络（Cloudflare R2） |
| 🇨🇳 国内 | <https://dl.bpcd.site/releases/index.html> | 中国大陆网络（阿里云 OSS） |
| 🗄 归档 | [GitHub Releases](../../releases) | 历史版本与校验，下载速度不保证 |

三条线路的内容完全一致，逐字节可校验。国内访问请优先用国内线路。

## 平台与安装包

| 平台 | 文件名 | 说明 |
| --- | --- | --- |
| Windows | `hyper_music-<版本>-windows-setup.exe` | Windows 10 / 11 x64，安装向导 |
| Android 手机 | `hyper_music-mobile-<版本>-arm64-v8a.apk` | 主流 64 位机型，推荐 |
| Android 手机 | `hyper_music-mobile-<版本>-armeabi-v7a.apk` | 32 位老机型 / 部分电视盒子 |
| Android 车机 | `hyper_music-car-<版本>-<架构>.apk` | 车机横屏界面，与手机包不通用 |

> Android 包为分架构构建，**不要装错架构**：不确定就选 `arm64-v8a`；装完启动黑屏或闪退，多半是架构不符。
> 车机包与手机包是两个独立的 flavor，界面与交互针对横屏车机调优，不能互相替代。

## 安装

**Windows** — 运行 `setup.exe`，按向导完成安装。首次启动若被 SmartScreen 拦截，选择「更多信息 → 仍要运行」。

**Android** — 允许「安装未知来源应用」后直接安装 APK。升级安装会保留本地音乐库与播放记录。

**Android 车机** — 通过 U 盘或车机自带的应用安装器安装。部分车机需在工程模式或白名单中放行第三方 APK。

## 校验

每个版本目录下都附有 `SHA256SUMS.txt`，下载后可逐字节核对：

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt

# Windows PowerShell
Get-FileHash .\hyper_music-*-windows-setup.exe -Algorithm SHA256
```

清单同时以 JSON 形式发布：`manifest.json`（国内线路）与 `r2-manifest.json`（国际线路），可直接接入自动更新。

## 界面

界面截图将随最新版本更新后补充。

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

**HyperMusic** is a cross-platform local music library player with an Apple Music–style interface, available for Windows, Android and Android-based car head units.

This repository hosts **release artifacts only** — installers, checksums and release notes. The source code is not published on GitHub.

Download: [International (R2)](https://dl.bpcd.tech/releases/r2-index.html) · [China (OSS)](https://dl.bpcd.site/releases/index.html) · [GitHub Releases](../../releases)

Verify each download against `SHA256SUMS.txt` in the matching release folder.

</details>

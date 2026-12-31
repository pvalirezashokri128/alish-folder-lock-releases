<div align="center">

<a href="https://alish128.ir/alish-folder-lock/">
  <img src="docs/images/hero-banner.png" alt="Alish Folder Lock v1.0.0 — Fast Cross-Platform Folder Encryption" width="100%" />
</a>

<h1>Alish Folder Lock</h1>

<p><strong>Fast, lightweight, cross-platform folder encryption from your right-click menu.</strong><br/>Exclusive proprietary software engineered in Rust by <strong>Alireza Shokri (alish)</strong> — <a href="https://alish128.ir">www.alish128.ir</a></p>

<p>
  <a href="https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/release-v1.0.0-22C55E?style=flat-square&logo=github" alt="Release v1.0.0" /></a>
  <img src="https://img.shields.io/badge/platforms-Windows%20XP--11%20%7C%20Linux%20%7C%20macOS-2563EB?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/cipher-AES--256--GCM%20%2B%20Argon2id-10B981?style=flat-square" alt="AES-256-GCM + Argon2id" />
  <img src="https://img.shields.io/badge/license-Proprietary%20Freeware-0F172A?style=flat-square" alt="Proprietary Freeware" />
</p>

<p>
  <strong>English Guide</strong> · <a href="README.fa.md">🇮🇷 راهنمای کامل فارسی</a> · <a href="https://alish128.ir/alish-folder-lock/">🌐 Official Page (alish128.ir)</a> · <a href="https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/tag/v1.0.0">📦 Download v1.0.0</a>
</p>

</div>

> **Official Distribution Hub** — This repository hosts **official compiled releases, illustrated documentation, and issue tracking only**. Alish Folder Lock is **proprietary software** (source code is private and all rights are reserved by **alish / www.alish128.ir**). See [`LICENSE`](LICENSE).

---

## Why Alish Folder Lock?

A single ~890 KB native executable that encrypts entire folders—filenames (including Unicode/Persian), directory layout, timestamps, and contents—into one portable **`.flk`** container using authenticated **AES-256-GCM** and **Argon2id**.

- **One-click workflow** — Per-user setup (no admin / no `sudo`), right-click any folder → **`Lock Folder`**, enter a password or PIN.
- **Portable across OSes** — Lock on Windows, unlock on Linux or macOS (and vice versa) using the identical **`ALISHFLK v1`** container format.
- **Fast zero-copy streaming** — `4 MiB` parallel framed chunks deliver **235 MB/s lock** and **305 MB/s unlock** on a 512 MiB NVMe benchmark.
- **Zero dependencies & zero telemetry** — Fully offline. No `.NET`, Python, background daemons, or cloud servers.

<p align="center">
  <img src="docs/images/ui-showcase.png" alt="Alish Folder Lock UI Showcase" width="100%" />
</p>

---

## Download `v1.0.0`

| Platform | Package | Size | Official Mirror (`alish128.ir`) | GitHub Release |
| --- | --- | ---: | :---: | :---: |
| **Windows 10 / 11 (64-bit)** | `alish-folder-lock-windows-x64.exe` | 890 KB | [Download](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-windows-x64.exe) | [Download](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-windows-x64.exe) |
| **Windows 10 / 11 (32-bit)** | `alish-folder-lock-windows-x86.exe` | 829.5 KB | [Download](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-windows-x86.exe) | [Download](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-windows-x86.exe) |
| **Windows XP SP3 → 11 (32-bit)** | `alish-folder-lock-windows-xp-to-11-x86.exe` | 857.5 KB | [Download](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-windows-xp-to-11-x86.exe) | [Download](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-windows-xp-to-11-x86.exe) |
| **Linux x86_64 (static `musl`)** | `alish-folder-lock-linux-x86_64.tar.gz` | 396.8 KB | [Download](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-linux-x86_64.tar.gz) | [Download](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-linux-x86_64.tar.gz) |
| **Linux ARM64 (static `musl`)** | `alish-folder-lock-linux-aarch64.tar.gz` | 359.3 KB | [Download](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-linux-aarch64.tar.gz) | [Download](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-linux-aarch64.tar.gz) |
| **macOS Universal (Intel + M1–M4)** | `alish-folder-lock-macos-universal.tar.gz` | 603.3 KB | [Download](https://alish128.ir/downloads/alish-folder-lock/alish-folder-lock-macos-universal.tar.gz) | [Download](https://github.com/pvalirezashokri128/alish-folder-lock-releases/releases/download/v1.0.0/alish-folder-lock-macos-universal.tar.gz) |

<details>
<summary><strong>Advanced Integrity Verification (Optional — SHA-256)</strong></summary>

Normal users can simply download and run the official binary from `alish128.ir` or this release page. For IT administrators and automated verification, official checksums are published in [`SHA256SUMS.txt`](https://alish128.ir/downloads/alish-folder-lock/SHA256SUMS.txt):

| File | SHA-256 |
| --- | --- |
| `alish-folder-lock-windows-x64.exe` | `bd96b571fab1f24e0ee63185b8b0372d5d5c40bd4915162fef6b32ed9d042b22` |
| `alish-folder-lock-windows-x86.exe` | `efe3a3ac05803b72a4779aab661bd17fd078d03a986e1e138d46b80d2861a1cf` |
| `alish-folder-lock-windows-xp-to-11-x86.exe` | `e94f38a0598ab90e7b7204a538dc7e142ba166f137894c20b4aea46f806e2b11` |
| `alish-folder-lock-linux-x86_64.tar.gz` | `e48a214cd3168c43312169000828deade900300b036c71c215913843e3f9c9f5` |
| `alish-folder-lock-linux-aarch64.tar.gz` | `b9f73dd3fedbdc7a6c1a712eea8fc8cdc999587b9353d1176d34c4dd43b04e0e` |
| `alish-folder-lock-macos-universal.tar.gz` | `c21c6f226754225fd1576be99ab923c19b05fd766dbe9beac4a7033ee551d318` |

</details>

---

## App & `.flk` Icons

<p align="center">
  <img src="docs/images/icons-dark.png" alt="Alish Folder Lock App Icon and .flk Vault Icon" width="90%" />
</p>

## Visual Guide — Windows

1. **Install once (no admin required):** Launch the `.exe` and click **`Install`**. Adds `Lock Folder` / `Unlock Folder` to your per-user right-click menu. Uninstalling never deletes your `.flk` files.
   <p align="center"><img src="docs/images/setup.png" alt="Setup Window" width="540" /></p>
2. **Lock any folder:** Right-click a folder → **`Lock Folder`**, enter a password or PIN twice, and click **`Lock`**.
   <p align="center"><img src="docs/images/lock.png" alt="Lock Folder Dialog" width="500" /></p>
3. **Unlock any `.flk` vault:** Double-click any `.flk` file (or right-click → **`Unlock Folder`**). Wrong passwords shake and fail instantly before writing anything to disk.
   <p align="center"><img src="docs/images/unlock.png" alt="Unlock Folder Dialog" width="500" /></p>
4. **Portable mode (USB):** Drag & drop any folder or `.flk` file directly onto the `.exe` without installing.

## Linux & macOS

**Linux (Ubuntu, Debian, Fedora, Arch, Mint, Kali, Alpine, Raspberry Pi OS):**
```sh
tar -xzf alish-folder-lock-linux-x86_64.tar.gz
chmod +x alish-folder-lock-linux-x86_64
./alish-folder-lock-linux-x86_64 install
```
Supports **Nautilus**, **Caja**, **Nemo**, and **Dolphin (KDE 5/6)** with automatic `zenity` / `kdialog` GUI prompts or hidden terminal entry (`stty -echo`).

**macOS Universal (Intel + Apple Silicon M1–M4):**
```sh
tar -xzf alish-folder-lock-macos-universal.tar.gz
chmod +x alish-folder-lock-macos-universal
xattr -d com.apple.quarantine alish-folder-lock-macos-universal
./alish-folder-lock-macos-universal install
```
Installs Finder **Quick Actions** (`Lock Folder` / `Unlock Folder`) using native hidden `osascript` prompts.

---

## Architecture & Performance

<p align="center">
  <img src="docs/images/architecture.png" alt="ALISHFLK v1 Architecture and Benchmarks" width="100%" />
</p>

| Workload (i5-7300U + NVMe SSD) | Argon2id KDF | Lock Speed | Unlock Speed |
| --- | ---: | ---: | ---: |
| **512 MiB large file (`4 MiB` zero-copy chunks)** | ~174 ms | **235 MB/s** (`2.176 s`) | **305 MB/s** (`1.678 s`) |
| **128.8 MiB mixed folder** | 173.9 ms | **138 MB/s** | **127 MB/s** |

<details>
<summary><strong>Installation & Compatibility Notes</strong></summary>

- **Windows first launch:** Until an OV/EV Code Signing certificate is added in a future signed release, Windows SmartScreen may display *More info → Run anyway* on first launch.
- **Windows XP SP3–7 legacy build:** `alish-folder-lock-windows-xp-to-11-x86.exe` targets native PE `5.01` with XP-native DLLs only (validated to launch on Windows 10; perform a quick VM smoke test prior to critical legacy rollouts).
- **Forgotten passwords:** Zero backdoors, zero cloud recovery. Lost passwords cannot be decrypted.

</details>

---

## Official Links & Support

- 🌐 **Official Website & Direct Downloads:** [https://alish128.ir/alish-folder-lock/](https://alish128.ir/alish-folder-lock/) (`www.alish128.ir`)
- 🇮🇷 **راهنمای کامل فارسی:** [README.fa.md](README.fa.md)
- 🐛 **Bug Reports & Feature Requests:** [Issues](https://github.com/pvalirezashokri128/alish-folder-lock-releases/issues)
- © **2026–2027 Alireza Shokri (`alish`) — All Rights Reserved** (`info@alish128.ir`)

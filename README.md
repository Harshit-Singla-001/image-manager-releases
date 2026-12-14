<div align="center">

# Image Manager Turbo

**All-in-one online & offline image studio, format converter, and PDF/Word toolkit — powered by a fast, 100% local processing engine.**

<p>
  <a href="https://image-manager-theta.vercel.app/">Launch Web App</a> &nbsp;&bull;&nbsp;
  <a href="#-downloads">Downloads</a> &nbsp;&bull;&nbsp;
  <a href="#-key-features">Features</a> &nbsp;&bull;&nbsp;
  <a href="#-how-it-works">How It Works</a> &nbsp;&bull;&nbsp;
  <a href="https://github.com/Harshit-Singla-001/image-manager-releases/issues/new">Report Bug</a>
</p>

<p>
  <img src="https://img.shields.io/github/v/release/Harshit-Singla-001/image-manager-releases?style=for-the-badge&color=10b981" alt="Latest Release" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Android%20%7C%20Web-4F9CF9?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/Processing-100%25%20Local%20Option-8b5cf6?style=for-the-badge" alt="Local Engine" />
  <img src="https://img.shields.io/badge/Privacy-Zero%20Account%20Required-059669?style=for-the-badge" alt="Privacy" />
</p>

</div>

---

## 📑 Table of Contents

- [About & Why Turbo](#-about--why-turbo)
- [Downloads](#-downloads)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [Quickstart](#-quickstart)
- [Privacy & Security](#-privacy--security)
- [Roadmap](#-roadmap)
- [Support](#-support)

---

## 💡 About & Why Turbo

This repository hosts the official **Windows** and **Android** release binaries for **[Image Manager](https://image-manager-theta.vercel.app/)**. While the web app works out of the box in your browser, running the local **Turbo Engine** unlocks full native CPU speed with zero cloud upload limits.

<table width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <h4>⚠️ Cloud File Limits</h4>
      <p>Browser uploads to cloud servers are often capped in size and batch count.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>🐢 Upload Latency</h4>
      <p>Sending large high-resolution photos over the internet slows down batch workflows.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>✅ Local Turbo Engine</h4>
      <p>Processes images directly on your own device CPU—instant, unlimited, and completely private.</p>
    </td>
  </tr>
</table>

---

## 📦 Downloads

| Platform | Package | Direct Download |
| :--- | :--- | :--- |
| **Windows (64-bit)** | Desktop Engine Bundle (`.zip`) | [Download ImageManagerTurbo.zip](https://github.com/Harshit-Singla-001/image-manager-releases/releases/download/v1.0.0/ImageManagerTurbo.zip) |
| **Windows (64-bit)** | Standalone Executable (`.exe`) | [Download ImageManagerTurbo.exe](https://github.com/Harshit-Singla-001/image-manager-releases/releases/download/v1.0.0/ImageManagerTurbo.exe) |
| **Android** | Mobile App (`.apk`) | [Download ImageManagerTurbo.apk](https://github.com/Harshit-Singla-001/image-manager-releases/releases/download/v1.0.0/ImageManagerTurbo.apk) |

---

## ✨ Key Features

- **Universal Format Conversion:** Convert between PNG, JPG/JPEG, WEBP, AVIF, HEIC/HEIF, TIFF, BMP, GIF, ICO, and PDF.
- **Smart Compress & Decompress:** Hit an exact target file size in KB or adjust quality percentage with live preview.
- **PDF & Word Toolkit:** Extract embedded images or full pages from PDF and `.docx` files, or compile images into PDF/Word documents.
- **Passport Photo Grid (300 DPI):** Generate print-ready passport sheets (A4 / 4×6 / custom) with cut guides and borders.
- **Portrait Studio:** Apply ambient lens blur, DSLR bokeh, studio lighting, and aspect framing.
- **Watermark & Object Eraser:** Brush or box-select unwanted marks and cleanly inpaint them.
- **Collage Builder & Workflow Recipes:** Build freeform or grid collages with 1° angle control, and chain multi-step recipes for 1-click batch automation.

---

## 🏛️ How It Works

When the local Turbo Engine is running on your device, the Image Manager interface automatically detects it and routes heavy image/document tasks locally instead of over the internet.

```mermaid
flowchart LR
    A[User Browser / Mobile UI] -->|Auto-Detects Local Engine| B[Local Turbo Engine]
    B --> C[On-Device Image & PDF Processing]
    C --> D[Instant Download / Output]
```

<details>
<summary><b>🔍 Supported Operating Systems & Requirements</b></summary>

- **Windows:** Windows 10 / 11 (64-bit) — no Python or extra dependencies required.
- **Android:** Android 8.0+ (arm64-v8a / armeabi-v7a / x86_64).
- **Web:** Any modern desktop or mobile browser at [image-manager-theta.vercel.app](https://image-manager-theta.vercel.app/).

</details>

---

## 🚀 Quickstart

### Windows Desktop
1. Download **`ImageManagerTurbo.zip`** (or `ImageManagerTurbo.exe`) from the [Downloads](#-downloads) table above.
2. Extract the archive and double-click **`ImageManagerTurbo.exe`**.
   - *If Windows SmartScreen appears, click **More info → Run anyway**.*
3. Open **[Image Manager](https://image-manager-theta.vercel.app/)** — the app will automatically connect to your local engine.

### Android Mobile
1. Download **`ImageManagerTurbo.apk`** on your phone.
2. Tap the downloaded file and allow installation from your browser if prompted.
3. Open **Image Manager Turbo** to process photos and documents directly on your device.

---

## 🛡️ Privacy & Security

- **No Account Needed:** Use all tools without signing up or sharing personal details.
- **Local Execution:** With the Windows `.exe` or Android `.apk`, your files never leave your device.
- **Hardened Processing:** All uploads and file operations validate file signatures and restrict access strictly to temporary workspace files.

---

## 🗺️ Roadmap

- [x] Standalone Windows & Android Turbo Engines (`v1.0.0`)
- [x] Batch conversion, compression, PDF/Word utilities, and Workflow Recipes
- [x] Low-RAM dynamic library loading & upload hardening
- [ ] Optional user accounts & cloud sync
- [ ] Signed Windows installer (zero SmartScreen warning)

---

## 🤝 Support

Found a bug or have a feature request? Open an issue in the **[Issues](https://github.com/Harshit-Singla-001/image-manager-releases/issues)** tab.

<p align="right">(<a href="#image-manager-turbo">⬆️ Back to top</a>)</p>

<div align="center">

# Image Manager & Turbo Engine

**A complete, privacy-first image studio, format converter, and PDF/Word toolkit — available on the Web, Windows Desktop, and Android.**

<p>
  <a href="https://image-manager-theta.vercel.app/">Launch Web App</a> &nbsp;&bull;&nbsp;
  <a href="#-about-the-project">About the Project</a> &nbsp;&bull;&nbsp;
  <a href="#-downloads">Downloads</a> &nbsp;&bull;&nbsp;
  <a href="#-security--privacy">Security</a> &nbsp;&bull;&nbsp;
  <a href="https://github.com/Harshit-Singla-001/image-manager-releases/issues/new">Report Bug</a>
</p>

<p>
  <img src="https://img.shields.io/github/v/release/Harshit-Singla-001/image-manager-releases?style=for-the-badge&color=10b981" alt="Latest Release" />
  <img src="https://img.shields.io/badge/Platform-Web%20%7C%20Windows%20%7C%20Android-4F9CF9?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/Processing-100%25%20Local%20Option-8b5cf6?style=for-the-badge" alt="Local Engine" />
  <img src="https://img.shields.io/badge/Privacy-Zero%20Account%20Required-059669?style=for-the-badge" alt="Privacy" />
</p>

</div>

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Core Tools & Capabilities](#-core-tools--capabilities)
- [Why Use the Local Turbo Engine?](#-why-use-the-local-turbo-engine)
- [Downloads](#-downloads)
- [Quickstart](#-quickstart)
- [Security & Privacy](#-security--privacy)
- [Roadmap](#-roadmap)
- [Support](#-support)

---

## 🌟 About the Project

**[Image Manager](https://image-manager-theta.vercel.app/)** is an all-in-one visual editing, document extraction, and batch automation studio built to replace dozens of fragmented online tools. Instead of uploading photos to ad-heavy websites with paywalls and watermarks, Image Manager gives you a unified workspace for everyday image and document tasks.

You can use **Image Manager** in two ways:
1. **Web Studio ([image-manager-theta.vercel.app](https://image-manager-theta.vercel.app/)):** Instant browser-based access with zero installation.
2. **Turbo Engine (Windows & Android):** Official local companion apps hosted in this repository that run the entire processing engine directly on your own device CPU—removing cloud file-size limits and keeping your files completely offline.

---

## ✨ Core Tools & Capabilities

- **Format Conversion:** Convert seamlessly across PNG, JPG/JPEG, WEBP, AVIF, HEIC/HEIF, TIFF, BMP, GIF, ICO, and PDF.
- **Smart Compress & Decompress:** Compress images to an exact KB ceiling, tune quality percentage, or expand image file size when needed.
- **PDF & Word (`.docx`) Toolkit:** Extract embedded images or full pages from PDF and Word documents, or compile multiple images into a single PDF or `.docx` file.
- **Passport Photo Grid (300 DPI):** Generate print-ready passport & ID photo sheets (A4, 4×6, or custom sizes) with cut guides and borders, exported as PNG, JPEG, or PDF.
- **Portrait Studio:** Apply ambient lens blur, DSLR bokeh depth-of-field, studio lighting, and social aspect-ratio framing (`9:16`, `4:5`, `3:2`, `1:1`, etc.).
- **Watermark & Object Eraser:** Brush or box-select watermarks, stamps, or blemishes and cleanly inpaint them.
- **Collage Builder:** Arrange photos in preset grids or a freeform custom canvas with `1°` rotation precision and free resizing.
- **Region Censor & Highlighter:** Blur, pixelate, redact sensitive areas, or annotate images with shapes, markers, and text.
- **Digital Signature Studio:** Draw, type, or extract clean transparent signatures and overlay them onto images.
- **Workflow Recipes & Batch Processing:** Run bulk conversions/edits with instant ZIP export, or chain multi-step recipes for 1-click automation.

---

## ⚡ Why Use the Local Turbo Engine?

<table width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <h4>⚠️ Cloud Upload Caps</h4>
      <p>Free cloud servers limit batch sizes and maximum file dimensions to protect server memory.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>🚀 Native CPU Speed</h4>
      <p>The local Turbo Engine processes large 4K/UHD images and multi-page documents with zero upload delay.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>🔒 100% Offline Privacy</h4>
      <p>Your photos, IDs, and documents never leave your Windows PC or Android phone.</p>
    </td>
  </tr>
</table>

---

## 📦 Downloads

Direct downloads for the latest **v1.0.0** release:

| Platform | Package | Direct Download |
| :--- | :--- | :--- |
| **Windows (64-bit)** | Desktop Engine Bundle (`.zip`) | [Download ImageManagerTurbo.zip](https://github.com/Harshit-Singla-001/image-manager-releases/releases/download/v1.0.0/ImageManagerTurbo.zip) |
| **Android (8.0+)** | Mobile App (`.apk`) | [Download ImageManagerTurbo.apk](https://github.com/Harshit-Singla-001/image-manager-releases/releases/download/v1.0.0/ImageManagerTurbo.apk) |

---

## 🚀 Quickstart

### Windows Desktop
1. Download **[ImageManagerTurbo.zip](https://github.com/Harshit-Singla-001/image-manager-releases/releases/download/v1.0.0/ImageManagerTurbo.zip)**.
2. Extract the `.zip` folder and double-click **`ImageManagerTurbo.exe`**.
   - *If Windows SmartScreen appears, click **More info → Run anyway**.*
3. Open **[Image Manager](https://image-manager-theta.vercel.app/)** — the web studio automatically detects and connects to your local engine.

### Android Mobile
1. Download **[ImageManagerTurbo.apk](https://github.com/Harshit-Singla-001/image-manager-releases/releases/download/v1.0.0/ImageManagerTurbo.apk)** on your phone.
2. Open the downloaded file and allow installation from your browser if prompted.
3. Launch **Image Manager Turbo** to edit and convert images directly on your device.

---

## 🛡️ Security & Privacy

- **Zero Account & Zero Tracking:** No sign-up, no personal data collection, and no third-party ad trackers.
- **Strict File Validation:** Every uploaded file is verified against its real binary signature/format (blocking spoofed files and unsafe active scripts).
- **Isolated Workspace Scope:** File operations are strictly confined to temporary session workspaces with path-traversal protection.
- **Local-First Architecture:** When using `ImageManagerTurbo.zip` (Windows) or `ImageManagerTurbo.apk` (Android), all processing happens on your own hardware over loopback (`127.0.0.1`) with no external data transmission.
- **Source Separation:** This public repository distributes verified release binaries only; internal infrastructure and source code remain private.

---

## 🗺️ Roadmap

- [x] Web Studio + Windows & Android Turbo Engines (`v1.0.0`)
- [x] Batch processing, Workflow Recipes, Passport Grid, Portrait Studio, and Watermark Eraser
- [x] Hardened upload validation, strict CORS, rate limiting, and low-RAM optimization
- [ ] Optional user accounts & saved cloud workspaces
- [ ] Code-signed Windows installer

---

## 🤝 Support

Found a bug or have a feature suggestion? Open an issue in the **[Issues](https://github.com/Harshit-Singla-001/image-manager-releases/issues)** tab.

<p align="right">(<a href="#image-manager--turbo-engine">⬆️ Back to top</a>)</p>

# NativeBox Installation Guide

**Official Website:** https://nativebox.site  
**Official GitHub:** https://github.com/RimvydopOfficial/NativeBox

---

## Release Availability

NativeBox is preparing for **V1.0.0 Early Access**:

- **January 6, 2027:** First Official Reveal (website & official YouTube video).
- **January 8, 2027:** Official V1.0.0 Early Access Launch begins.

Official APK packages are **not yet published**. Once released, download NativeBox **only** from official sources:

1. **GitHub Releases:** https://github.com/RimvydopOfficial/NativeBox/releases
2. **Official Website:** https://nativebox.site
3. **Google Play Closed Testing** (once the testing track is officially announced and opened)

> **Security Warning:** Never install unofficial, re-uploaded, or third-party modified NativeBox APKs. Always verify the SHA-256 checksum listed in the official GitHub Release notes.

---

## Device Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **Android Version** | Android 8.0 (API 26) | Android 13 – Android 16 (API 33–36) |
| **CPU Architecture** | 64-bit ARM (`arm64-v8a`) | Snapdragon / flagship ARMv8.2+ SoC |
| **Memory (RAM)** | 4 GB | 6 GB – 12 GB+ |
| **Free Storage** | 6 GB | 12 GB+ (Ubuntu + KDE Plasma 6 + user apps) |
| **Display** | Any Android screen (responsive UI) | Landscape tablet (1280×800 to 2560×1600+) |
| **GPU Acceleration** | Software rendering (LLVMpipe) | Qualcomm Adreno GPU with `/dev/kgsl-3d0` (for isolated Turnip + Zink) |
| **Multi-Arch Translation** | Native ARM64 works on 4 KB & 16 KB kernels | 4 KB Android kernel page size required for optional Box64 / Wine+FEX |

---

## How Installation Will Work (V1.0.0 Early Access)

1. **Download & Verify**
   - Download the official NativeBox APK from GitHub Releases (or enroll via Google Play Closed Testing once open).
   - Verify the APK's SHA-256 checksum against the release announcement before installing.
2. **First-Time Setup Wizard**
   - Launch NativeBox and complete the guided setup flow:
     1. **Language Selection**
     2. **Wi-Fi & Network Check**
     3. **Privacy Policy & Terms**
     4. **Automatic Ubuntu 26.04 LTS ARM64 + KDE Plasma 6 Setup** (supports online download or local archive import via Android Storage Access Framework)
     5. **First-Launch Welcome → NativeBox Home**
3. **Launch Desktop**
   - Tap **Start** on NativeBox Home to boot directly into KDE Plasma 6 Wayland.
4. **Optional Isolated Add-Ons (Inside NativeBox)**
   - **Hardware GPU Acceleration (Adreno Turnip + Zink):** Installable via NativeBox Settings or Software Center into `/opt/nativebox/gpu/turnip/` without modifying Ubuntu system packages.
   - **Multi-Arch Compatibility (Box64, Hangover Wine + FEX, DXVK, VKD3D-Proton):** Opt-in via NativeBox Settings → Compatibility or Software Center on eligible 4 KB page-size devices, strictly isolated under `/opt/nativebox/compat/`.

---

## Upgrading Without Data Loss

- Future official builds install **in-place** over existing NativeBox installations while preserving your Ubuntu ARM64 root filesystem, installed Linux applications, and user files.
- Do not uninstall NativeBox or clear Android App Data if you wish to keep your existing Linux filesystem intact.

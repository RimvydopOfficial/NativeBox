# ☁️ NativeBox

### Real PC. Real Linux. Anywhere.

**NativeBox** brings a mobile Linux desktop workstation experience to Android devices, powered by **Ubuntu 26.04 LTS ARM64** and **KDE Plasma 6** over native Wayland.

Our vision is to turn capable Android tablets and phones into a practical, touch-friendly Linux computing platform for productivity, creativity, software development, education, and compatible gaming — without relying on traditional PRoot syscall emulation.

**Website:** https://nativebox.site  
**GitHub:** https://github.com/RimvydopOfficial/NativeBox

---

## 🚀 NativeBox V1.0.0 Early Access

NativeBox is preparing for its official Early Access launch:

- **January 6, 2027** — **First Official Reveal** on https://nativebox.site and the official YouTube announcement video.
- **January 8, 2027** — **Official NativeBox V1.0.0 Early Access Launch** begins.

Follow https://nativebox.site and this repository for official announcements, release packages, and testing updates.

---

## ✨ Confirmed Capabilities & Experimental Features

### Confirmed Core Platform
- **Ubuntu 26.04 LTS (ARM64)** Linux userland running directly on ARM64 without PRoot or ptrace.
- **KDE Plasma 6 (Wayland)** desktop environment with a dark obsidian + Cloud-Yellow theme, responsive scaling, and landscape-first touch usability.
- **Native Android Wayland Compositor** with touch, mouse, hardware keyboard, stylus/pen (`zwp_tablet_manager_v2`), and relative pointer (`zwp_relative_pointer_v1`) support.
- **Desktop Audio Bridge:** PulseAudio to Android AAudio output with automatic idle stream release.
- **Software Management:** NativeBox Software Center (Ubuntu APT, AppStream metadata, and FUSE-less ARM64 AppImage support) alongside KDE Discover.
- **NativeBox Desktop Suite:** Standalone NativeBox Welcome Center, NativeBox Tutorial, and NativeBox Software Center.
- **Touch Controls & Peripherals:** On-screen Touch Game Controls overlay (virtual keyboard/mouse for compatible games), physical USB/Bluetooth gamepad bridge, and Full-Screen Gaming Mode HUD.
- **Android Integration:** Scoped Android File Sharing (direct shared folder, Android SAF folder linking, and USB OTG quick-mount), bidirectional text and PNG image clipboard sync, and live System Monitor.

### Hardware-Dependent & Experimental Features
- **Adreno Hardware GPU Acceleration & Rootless XWayland:** Isolated Mesa Turnip KGSL Vulkan + Mesa Zink OpenGL 4.6 on supported Qualcomm Adreno devices (`/dev/kgsl-3d0`), with automatic LLVMpipe software rendering fallback on unsupported GPUs.
- **Isolated Multi-Architecture Compatibility (`/opt/nativebox/compat/`):** Opt-in Box64 Dynarec, Hangover ARM64EC Wine + FEX-Emu, DXVK, and VKD3D-Proton on **4 KB kernel page-size** Android devices. Compatibility varies by application and game; experimental features are not universally supported across all titles or devices.

See [docs/FEATURES.md](docs/FEATURES.md) for the detailed breakdown of confirmed vs. experimental capabilities.

---

## 📱 Supported Platform

- **OS:** Android 8.0+ (API 26+); verified on Android 16 (API 36) hardware.
- **Architecture:** 64-bit ARM (`arm64-v8a`).
- **Recommended Hardware:** Landscape Android tablets or phones with 6 GB+ RAM and 10 GB+ free internal storage for Ubuntu 26.04 + KDE Plasma 6 and applications.
- **Multi-Arch Translation Requirement:** Isolated Box64 and Wine/FEX features require a **4 KB Android kernel page size**; 16 KB page-size devices run native ARM64 Linux applications cleanly with translation layers safely disabled.

---

## 📦 Installation & Downloads

- Official release packages and verified SHA-256 checksums will be published through **GitHub Releases** once **NativeBox v1.0.0 Early Access** is ready.
- **No public APK is published yet.** Do not download unofficial, re-hosted, or modified NativeBox packages.
- See [docs/INSTALLATION.md](docs/INSTALLATION.md) and [docs/RELEASES.md](docs/RELEASES.md) for installation guidance and upcoming release verification details.

---

## 🧪 Early Access & Google Play Testing

NativeBox Early Access testing is currently being prepared:

- **Google Play Closed Testing** (direct opt-in access to Early Access builds for enrolled testers) is separate from **Public Pre-Registration** (general release notification).
- Google Play Closed Testing is **not open yet**. Official registration instructions and verified opt-in links will be announced on https://nativebox.site and in this repository once the track is live.

---

## 📚 Documentation

- [Installation Guide](docs/INSTALLATION.md) — System requirements, official download sources, checksum verification, and first-time setup overview.
- [Features Overview](docs/FEATURES.md) — Detailed list of confirmed features, hardware-dependent capabilities, and experimental components.
- [Frequently Asked Questions (FAQ)](docs/FAQ.md) — Compatibility, 4 KB vs. 16 KB devices, GPU support, testing tracks, and known limitations.
- [Release Guide](docs/RELEASES.md) — Official release policy and template for upcoming GitHub Releases (`v1.0.0-early-access`).
- [Screenshots](screenshots/README.md) — Official screenshots will be published starting with the January 6, 2027 First Reveal.

---

## ⚠️ Development Status & Known Limitations

NativeBox is under active development toward **V1.0.0 Early Access**:

- Experimental multi-architecture translation (Box64, Wine/FEX, DXVK, VKD3D-Proton) is opt-in, requires a 4 KB kernel page size, and does not guarantee compatibility with every x86/x86-64 or Windows application.
- Ubuntu 26.04's `box64` package does not include 32-bit x86 Linux (`Box32`) translation; 32-bit Windows applications run through Hangover WoW64 instead.
- Kernel-level anti-cheat systems (EAC, BattlEye, Vanguard, etc.) and KVM hardware virtualization (`/dev/kvm`) are unsupported in unprivileged Android environments.
- Android 12–16 Phantom Process Killer limits may affect heavy background workloads unless configured via Android Developer Options.
- Hardware video encoding (VA-API/NVENC) and unprivileged user-namespace sandboxing (`unshare(CLONE_NEWUSER)`) are restricted by Android SELinux; NativeBox uses software encoding and FUSE-less AppImage extraction where needed.

---

## 🌐 Official Channels

- **Official Website:** https://nativebox.site
- **NativeBox GitHub:** https://github.com/RimvydopOfficial/NativeBox
- **NativeBox YouTube:** https://www.youtube.com/@NativeBox-yt
- **Creator Channel (Rimvydop+):** https://www.youtube.com/@rimvydoplus

---

## 🐛 Issue Reporting & Contact

- **Website:** https://nativebox.site
- **Issue Tracker:** https://github.com/RimvydopOfficial/NativeBox/issues

When reporting a bug, please include:
1. Device model, SoC/GPU, RAM, and Android version.
2. NativeBox version and whether hardware GPU acceleration or isolated compatibility layers were enabled.
3. Clear steps to reproduce the issue and any relevant error messages (remove personal paths or sensitive information before posting logs).

---

## 📜 Licensing

NativeBox's project license is under review alongside third-party runtime and dependency attribution requirements. No license file is published yet; official licensing terms will be added once approved by the project owner.

---

**NativeBox — Real PC. Real Linux. Anywhere.** ☁️

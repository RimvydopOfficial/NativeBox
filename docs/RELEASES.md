# NativeBox GitHub Releases Preparation Guide

This document defines the release publication checklist and standard template for official **NativeBox** GitHub Releases.

> **Status:** Planned first public release is **NativeBox v1.0.0 Early Access** (launch target: **January 8, 2027**). **Do not publish an APK or create a GitHub Release until the project owner has reviewed and approved the signed build, checksum, and distribution package.**

---

## Pre-Release Verification Checklist

Before creating a public GitHub Release:

- [ ] Build signed with the project owner's approved release signing key (keep keystores and passwords strictly offline and never commit them to Git).
- [ ] Verify APK integrity (`apksigner verify --verbose`) and generate the canonical **SHA-256** checksum.
- [ ] Run JVM unit test suite and real-device regression testing on supported ARM64 Android hardware.
- [ ] Confirm `app/src/main/assets/launch_config.json` contains verified official URLs and accurate `closedTestingOpen` status.
- [ ] Confirm third-party licensing notices and attribution requirements are approved by the project owner.
- [ ] Confirm no debug artifacts, test scripts, private logs, or unreleased spoilers are attached.

---

## Official Release Template — `v1.0.0-early-access`

````markdown
# NativeBox v1.0.0 Early Access

**NativeBox — Real PC. Real Linux. Anywhere.**

- **Version:** `v1.0.0-early-access`
- **Release Date:** January 8, 2027
- **Website:** https://nativebox.site

## Highlights
- Ubuntu 26.04 LTS ARM64 + KDE Plasma 6 Wayland desktop running directly on Android (no PRoot, no Android root required).
- Guided onboarding, obsidian-dark + Cloud-Yellow Desktop Toolbar, responsive DPI scaling, and PulseAudio → AAudio desktop audio.
- Standalone NativeBox Welcome Center, NativeBox Tutorial, and NativeBox Software Center (Ubuntu APT, AppStream, FUSE-less AppImages) alongside KDE Discover.
- Touch Game Controls overlay, stylus (`zwp_tablet_manager_v2`), physical gamepad bridge, Full-Screen Gaming Mode HUD, System Monitor, bidirectional text/PNG clipboard, and Android File Sharing (Direct, SAF, USB OTG).
- Opt-in isolated Adreno Turnip KGSL Vulkan + Mesa Zink OpenGL 4.6 + Rootless XWayland (`/opt/nativebox/gpu/turnip/`).
- Opt-in isolated multi-architecture compatibility layer (`/opt/nativebox/compat/`) with Box64 Dynarec, Hangover ARM64EC Wine + FEX-Emu, DXVK, and VKD3D-Proton on 4 KB kernel page-size devices.

## Supported Android Requirements
- **Android:** Android 8.0+ (API 26+); tested on Android 16 (API 36).
- **ABI:** 64-bit ARM (`arm64-v8a`).
- **Recommended:** 6 GB+ RAM, 12 GB+ free storage, landscape display.
- **Note:** Optional Box64 and Wine/FEX translation requires a 4 KB Android kernel page size.

## Installation Instructions
1. Download the official APK attached to this release.
2. Verify the SHA-256 checksum matches the hash listed below.
3. Install the APK on your ARM64 Android device and follow the in-app Setup Wizard.
4. For upgrades from an earlier official build, install in-place without uninstalling to preserve your Ubuntu filesystem and files.

## Known Issues & Limitations
- Experimental multi-architecture translation does not guarantee compatibility with every x86-64 or Windows application/game.
- Ubuntu 26.04's `box64` package does not include 32-bit x86 Linux (`Box32`) translation; 32-bit Windows apps run via Hangover WoW64.
- Hardware Vulkan/OpenGL acceleration requires a supported Qualcomm Adreno GPU (`/dev/kgsl-3d0`); other GPUs use LLVMpipe software rendering.
- Kernel-level anti-cheat (EAC, BattlEye, Vanguard) and KVM virtualization (`/dev/kvm`) are unsupported.

## Verified APK Checksum (SHA-256)
```text
<SHA256_HASH_HERE>  NativeBox-v1.0.0-early-access-arm64.apk
```
````

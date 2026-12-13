# NativeBox Features Overview

NativeBox is built to provide a genuine Linux desktop computing environment on Android without sacrificing system stability. This document clearly distinguishes **confirmed core features**, **hardware-dependent capabilities**, and **experimental features**.

---

## 1. Confirmed Core Platform Features

### Zero-PRoot Direct ARM64 Linux Execution
- Runs **Ubuntu 26.04 LTS ARM64** natively using an unprivileged ELF trampoline and guest compatibility hook — avoiding PRoot/ptrace overhead while preserving Android app sandboxing (no root access required).
- Fast cold start into **KDE Plasma 6** over native Wayland.

### Desktop Experience & Interface
- **KDE Plasma 6 Wayland** configured with a persistent dark palette and NativeBox Cloud-Yellow accents.
- **NativeBox Desktop Toolbar:** Obsidian-dark touch-friendly toolbar with searchable Application Launcher, system tray (Wi-Fi, battery, volume, clock), auto-hide mode with reveal pill, and automatic resolution + responsive KDE scaling.
- **Touch, Mouse, Keyboard & Stylus Input:** Touch mode, finger-as-mouse mode with two-finger scrolling and long-press right-click, hardware keyboard input, and native Wayland stylus/pen protocol (`zwp_tablet_manager_v2` with pressure and tilt where supported by hardware).

### NativeBox Standalone Linux Desktop Apps
- **NativeBox Welcome Center:** Quick overview of system status, applications, updates, personalization, network sync, privacy, and support.
- **NativeBox Tutorial:** Interactive guide covering KDE Plasma 6 basics, Dolphin, Konsole, Wi-Fi, software management, and troubleshooting.
- **NativeBox Software Center:** Independent Ubuntu APT, AppStream, and FUSE-less AppImage frontend featuring a compatibility matrix that distinguishes Supported, Experimental, and Unsupported apps — while keeping **KDE Discover** installed and functional.

### Desktop Audio & Android Integration
- **PulseAudio → AAudio Bridge:** 48 kHz stereo desktop audio routed into Android AAudio with automatic idle release to conserve battery.
- **Android File Sharing:** Direct shared directory, opt-in Android Storage Access Framework (SAF) folder linking, and USB OTG removable storage quick-mount with Dolphin Places integration.
- **Bidirectional Clipboard:** Text and PNG image (`image/png`) clipboard synchronization between Android and Linux desktop apps.
- **System Monitor & Gaming Mode HUD:** Live CPU, RAM, storage, and Android child-process headroom telemetry, plus a toggleable Full-Screen Gaming Mode overlay.
- **Touch Game Controls & Gamepad Bridge:** Customizable on-screen virtual keyboard/mouse overlay (WASD, arrows, Space/Shift/Ctrl/Enter, custom keys, mouse aim, saved profiles) plus USB/Bluetooth controller mapping.

---

## 2. Hardware-Dependent Capabilities

| Feature | Requirement | Fallback Behavior |
|---|---|---|
| **Adreno Turnip KGSL Vulkan 1.4** | Supported Qualcomm Adreno GPU with accessible `/dev/kgsl-3d0` | Falls back cleanly to LLVMpipe software rendering |
| **Mesa Zink OpenGL 4.6 & Rootless XWayland** | Adreno Turnip Vulkan + XWayland enabled in Settings | Uses software OpenGL (LLVMpipe) |
| **Stylus Pressure & Tilt** | Android stylus / active pen hardware | Standard touch and pointer input |
| **USB OTG File Sharing** | USB OTG capable device + SAF folder permission | Direct & SAF internal shared folders remain available |

---

## 3. Experimental Capabilities (Opt-In, Isolated)

All multi-architecture compatibility components are installed **strictly inside `/opt/nativebox/compat/`** so Ubuntu 26.04's `/usr/lib` and `dpkg` database remain untouched.

- **Box64 Dynarec + Userspace `binfmt` Routing:** Translates compatible x86-64 Linux ELF binaries and x86-64 AppImages on **4 KB kernel page-size** Android devices.
  - *Limitation:* Ubuntu 26.04's `box64` package does not include 32-bit x86 Linux (`Box32`) support.
- **Hangover ARM64EC Wine + FEX-Emu + DXVK / VKD3D-Proton:** Opt-in isolated Windows compatibility layer (`libarm64ecfex.dll`, `libwow64fex.dll`, `wowbox64.dll`) wired to Turnip Vulkan via DXVK (Direct3D 8–11) and VKD3D-Proton (Direct3D 12) on **4 KB page-size** devices.
  - *Limitation:* Application and game compatibility varies widely; not all Windows software or games will run. Kernel-level anti-cheat is unsupported.
- **FUSE-less AppImages:** Extracts Type-2 SquashFS AppImages (including `sharun`-packed ARM64 AppImages such as Prism Launcher) without `/dev/fuse`. Individual upstream AppImages may still depend on libraries or kernel features unavailable on Android.
- **Rootless Flatpak Helper:** Provides `--user` Flathub diagnostics and honest kernel capability probing; full Flatpak sandboxing depends on host kernel `unshare(CLONE_NEWUSER)` support, which is restricted on stock Android SELinux.

---

## 4. Permanently Unsupported on Unprivileged Android

- Kernel-level anti-cheat drivers (Easy Anti-Cheat, BattlEye, Vanguard, etc.).
- KVM hardware virtualization (`/dev/kvm`, Android Emulator, QEMU KVM acceleration).
- Privileged kernel modules, custom mounts, or system-level systemd services requiring Android root access.

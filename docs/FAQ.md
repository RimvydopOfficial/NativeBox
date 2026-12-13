# NativeBox Frequently Asked Questions (FAQ)

## General

### What is NativeBox?
**NativeBox** (*Real PC. Real Linux. Anywhere.*) is an Android application that runs a full **Ubuntu 26.04 LTS ARM64** and **KDE Plasma 6** desktop environment directly on your Android device without PRoot and without requiring Android root access.

### When does NativeBox V1.0.0 Early Access launch?
- **January 6, 2027:** First Official Reveal on https://nativebox.site and the official YouTube announcement video.
- **January 8, 2027:** Official NativeBox V1.0.0 Early Access launch begins.

### Does NativeBox require root access on Android?
No. NativeBox runs inside standard unprivileged Android app sandboxing.

---

## Testing & Downloads

### Where can I download NativeBox?
Official releases will be published through **GitHub Releases** (https://github.com/RimvydopOfficial/NativeBox/releases) and announced on https://nativebox.site once V1.0.0 Early Access launches. Do not download unofficial or re-hosted APKs.

### What is the difference between Google Play Closed Testing and Public Pre-Registration?
- **Google Play Closed Testing** is an opt-in track where enrolled Early Access testers receive direct Play Store access to test builds of NativeBox (`com.rimvydop.nativebox`).
- **Public Pre-Registration** only sends a notification when the public Play Store listing becomes available.

Google Play Closed Testing is **not open yet**. Official opt-in instructions will be shared on https://nativebox.site and this repository once the track is live.

---

## Hardware & Compatibility

### Which Android devices are supported?
64-bit ARM (`arm64-v8a`) Android devices running Android 8.0 (API 26) or newer. For a smooth KDE Plasma 6 desktop experience, a landscape tablet or phone with **6 GB+ RAM** and **12 GB+ free storage** is recommended.

### Why does NativeBox check for a 4 KB vs. 16 KB kernel page size?
Some newer Android devices use a **16 KB Linux kernel page size**. Native ARM64 Ubuntu and KDE Plasma 6 applications work normally on both 4 KB and 16 KB devices, while experimental x86-64/Windows translation layers (Box64 and standard FEX/Wine memory layouts) require a **4 KB kernel page size** and are automatically gated on 16 KB kernels to prevent crashes.

### Does GPU acceleration work on all Android GPUs?
Hardware Vulkan (Turnip KGSL) and OpenGL 4.6 (Mesa Zink) acceleration are supported on compatible **Qualcomm Adreno** GPUs with accessible `/dev/kgsl-3d0`. Devices with Mali, PowerVR, or unsupported GPUs automatically fall back to LLVMpipe software rendering so the desktop stays usable.

### Can NativeBox run every Windows or x86-64 application and game?
No. Multi-architecture translation (Box64, Hangover ARM64EC Wine + FEX-Emu, DXVK, VKD3D-Proton) is **experimental** and opt-in. Compatibility depends on the specific application, GPU driver support, RAM availability, and whether the title uses unsupported kernel anti-cheat.

### Why don't games with Easy Anti-Cheat, BattlEye, or Vanguard work?
Kernel-level anti-cheat systems require privileged kernel drivers that cannot run inside unprivileged Android environments or translation layers.

### Can I run KVM virtual machines or Android Emulator inside NativeBox?
No. Stock unprivileged Android apps cannot access `/dev/kvm`.

---

## Privacy & Licensing

### Does NativeBox collect analytics or send my Linux files to a server?
No. Ubuntu and KDE Plasma 6 run locally on your device. Internet access is used only when downloading official Linux/runtime packages, browsing the web, or installing applications you choose. Android shared folder access is strictly opt-in via Android Storage Access Framework.

### What license does NativeBox use?
NativeBox's project license is currently under review alongside third-party component attribution requirements. An official `LICENSE` file will be added once approved by the project owner.

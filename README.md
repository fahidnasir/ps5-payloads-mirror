# PS5 Payloads Mirror

This repository contains an automated mirror of useful payloads for the PlayStation 5.

## Available Payloads

<!-- PAYLOADS_START -->
| Payload | Version | Description | Last Updated | Source | Download |
| --- | --- | --- | --- | --- | --- |
| **onionHEN-beta** | `nightly-2026-12-02` | OnionHEN (Beta/pre-release channel.) | `2026-12-02` | [Source](https://github.com/aydencharles/onionHEN/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/onionHEN-beta_nightly-2026-12-02.elf) |
| **RecompStore** | `v3.0.0` | Homebrew app store for jailbroken PS5: installs and updates recompiled game ports, emulators, apps and tools. | `2026-11-30` | [Source](https://github.com/elripalda/RecompStore/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/RecompStore_v3.0.0.elf) |
| **ps5debug-NG** | `1.3.3` | PS5 debugger payload - userland TCP wire-protocol server hosted inside SceShellCore. | `2026-11-29` | [Source](https://github.com/OpenSourcereR-dev/ps5debug-NG/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/ps5debug-NG_1.3.3.elf) |
| **orbit-store** | `v1.9.7` | Download manager with resumable downloads, a native TV app and phone controls. | `2026-11-23` | [Source](https://github.com/saawant12/orbit-store-ps5/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/orbit-store_v1.9.7.elf) |
| **ProsperoMgr** | `v1.2.1` | Web-based all-in-one homebrew manager for PS5. | `2026-11-15` | [Source](https://github.com/notmaj0r/ProsperoMgr/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/ProsperoMgr_v1.2.1.elf) |
| **ShadowMountPlus-beta** | `1.7beta12` | A fully automated, background 'Auto-Mounter' payload for Jailbroken PlayStation 5 consoles. (Beta/pre-release channel.) | `2026-11-08` | [Source](https://github.com/drakmor/ShadowMountPlus/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/ShadowMountPlus-beta_1.7beta12.elf) |
| **blackbox** | `1.11.0` | Homebrew storefront and download manager for PS5. | `2026-10-15` | [Source](https://github.com/D3ATHLY/blackbox/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/blackbox_1.11.0.elf) |
| **pegasus-dl** | `v1.11.0` | Direct package downloading from your PS5. | `2026-10-09` | [Source](https://github.com/pegasus-ps5/pegasus-dl/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/pegasus-dl_v1.11.0.elf) |
| **Spectrum-Library** | `1.4.8` | Lightweight content manager that organizes and delivers supported game files. | `2026-10-01` | [Source](https://github.com/Phoenixx1202/Spectrum-Library/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/Spectrum-Library_1.4.8.elf) |
| **kylin-core-release** | `v2.0.0-community-lite` | Homebrew cheat loader and real-time game modifier. | `2026-10-01` | [Source](https://github.com/aydencharles/kylin-core-release/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/kylin-core-release_v2.0.0-community-lite.elf) |
| **elf-arsenal** | `v1.6.23` | All-in-one utility: PKG installer from links, download queue, firmware coverage (successor to Sonic Loader). | `2026-09-23` | [Source](https://git.etawen.dev/soniciso/elf-arsenal/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/elf-arsenal_v1.6.23.elf) |
| **apr-emu-updater** | `v2.0.6` | Keeps APR Emu up to date on installed titles, from a web interface on the console. | `2026-08-29` | [Source](https://github.com/tsuramatsu1/apr-emu-updater/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/apr-emu-updater_v2.0.6.elf) |
| **PS5-Game-Compressor** | `v1.0.4` | Compress, unpack, validate and repair ShadowMountPlus-mounted games. | `2026-08-21` | [Source](https://github.com/juma-sayeh/PS5-Game-Compressor/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/PS5-Game-Compressor_v1.0.4.elf) |
| **kstuff-toggle** | `0.6` | Boost homebrew game performance on your PS5 by disabling Kstuff after launching the game. | `2026-05-07` | [Source](https://github.com/EchoStretch/kstuff-toggle/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/kstuff-toggle_0.6.elf) |
| **kstuff** | `v1.6.7` | Dynamically patches the PS5 kernel to bypass security | `2026-01-04` | [Source](https://github.com/EchoStretch/kstuff/releases) | [Download](https://github.com/fahidnasir/ps5-payloads-mirror/releases/download/payloads-mirror/kstuff_v1.6.7.elf) |
<!-- PAYLOADS_END -->

## Use with PS5 Payload Manager

In [pldmgr](https://github.com/itsPLK/ps5-payload-manager) open **Settings → Manage Sources → Add Source** and paste:

```
https://raw.githubusercontent.com/fahidnasir/ps5-payloads-mirror/main/payloads_v2.json
```

`payloads.json` and `payloads_v2.json` are identical (both reference `icons.json` for icons); either URL works. If icons don't show after switching URLs, use **Settings → Repository Cache → Clear Cache** in the manager.

## Support & Suggestions

If you have suggestions for a new payload to be added or if there's an important issue with some payload, please report them in the [Issues section](https://github.com/fahidnasir/ps5-payloads-mirror/issues/new).

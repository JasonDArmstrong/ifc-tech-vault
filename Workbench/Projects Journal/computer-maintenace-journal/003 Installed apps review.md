---
serial: "003"
date: 2026-12-13
machine: AV workstation (ASUS PRIME Z490-P, i9-10900, built 2020)
topic: installed apps review, uninstall suggestions
status: review complete – no changes made – awaiting JD's decisions
---

# 003 Installed apps review

> [!info] Scope
> I reviewed 134 desktop programs and the Store apps, and checked them against the devices actually connected. **Nothing was uninstalled.**
> Inventory: `c:\ifc-projects\computer-maintenance\2026-12-13 Installed apps review\` (`installed-programs.csv`, `store-apps.csv`).
> Related: [[001 iCUE and Stream Deck investigation]], [[002 General health check]].

## Summary

- **About 45 removals are suggested.** Most are hardware software for devices that aren't connected, duplicate or old versions, and test tools.
- **Biggest win: two RAM RGB tools for brands you don't have.** Your RAM is Corsair, but Patriot Viper DRAM RGB and Universal Holtek RGB DRAM are installed. Like Armoury Crate, they poll the memory bus and add to the RGB software pile-up from 001.
- **Disk space:** roughly 8–10 GB, mostly old Adobe versions.
- **Keep** all the AV, capture, development, security and runtime software (list at the bottom).

## Group 1 – Remove: already in the 001 plan

Remove these during the 001 Phase 2 session, using the Armoury Crate Uninstall Tool and AI Suite 3 Cleaner.

| App | Notes |
| --- | --- |
| AI Suite 3, ASUS Motherboard | Do the BIOS Q-Fan setup first |
| Armoury Crate Service, ASUS Framework Service, ROG Live Service, GameSDK Service | Armoury Crate Uninstall Tool |
| AURA Service, AURA lighting effect add-on (x86 and x64), AURA Creator (Store), ASUSAmbientHAL64 (Store) | Armoury Crate Uninstall Tool |
| Razer Synapse | Settings → Apps |

## Group 2 – Remove: hardware that isn't in this PC

| App | Why |
| --- | --- |
| Patriot Viper DRAM RGB | RAM is Corsair. Polls the memory bus (RGB conflict risk) |
| Universal Holtek RGB DRAM | Same as above |
| Logitech Options, Logi Options+, Logi Plugin Service, Logi Web Connect | No Logitech device is connected (still runs at startup) |
| Focusrite USB driver 4.65 | No Focusrite interface is connected |
| Game Capture HD60 v2.1.1.5 driver | That's the non-Pro HD60, which isn't installed. **Keep the HD60 Pro driver** |
| Elgato Game Capture HD (2020 legacy app) | Replaced by 4K Capture Utility |
| Elgato Studio (Store) | Crashes twice a day (002) |
| Intel Graphics Experience (Store) | The Intel graphics are not in use (GTX 1660 SUPER) |
| HP Printer Control (Store) | Only if there's no HP printer on this PC |
| Bonjour | Only Stream Deck Mobile used it; Windows blocks its plug-in about 700 times in 90 days |

## Group 3 – Remove: old or duplicate versions

| App | Keep instead |
| --- | --- |
| Adobe Audition 2022 (1 GB) | Audition 2024 |
| Adobe InDesign 2022 (1.7 GB) | InDesign 2024 |
| Adobe Premiere Rush (1.8 GB) | Adobe discontinued it; use Premiere Pro |
| Audacity 3.0.0 (2021) | Audacity 3.7.9 |
| Monosnap | Greenshot (one screenshot tool is enough) |
| Windows Terminal Preview (Store) | Windows Terminal |
| Windows PC Health Check | Its only job was the Windows 11 upgrade check |
| Update for Windows 10 (KB5001716) | Leftover from Windows 10 |

## Group 4 – Remove: test and diagnostic tools

| App | Why |
| --- | --- |
| MSI Afterburner + RivaTuner Statistics Server | The RTSS overlay hooks into video apps and can interfere with OBS and capture. Remove unless you use it |
| Geeks3D FurMark | GPU stress test, not needed on a production PC |
| Process Hacker 2.39 | Old (2016) kernel driver, flagged by antivirus. Windows Task Manager or Sysinternals Process Explorer replaces it |
| Belarc Advisor 12, CPU-Z 1.96, Core Temp | Duplicates. Keep **HWiNFO64** and Speccy |
| Wireshark 3.4.6 + Npcap 1.31 + USBPcap | Old (2021) packet-capture drivers in the network and USB stacks. Remove, or update to current if you still capture traffic |
| WinDirStat 1.1.2 | Old. Everything (voidtools) finds files; reinstall WinDirStat 2.x if needed |

## Group 5 – Store apps you probably don't use

Skype (service ended), Mixed Reality Portal, 3D Viewer, Solitaire, Bing News, Bing Weather, Maps, People, Mail and Calendar (`windowscommunicationsapps`, retired), Clipchamp, Xbox app, Get Help, Feedback Hub, Spotify (on a church PC).

Keep the Xbox Game Bar and Identity Provider entries. Windows uses them, and they're harmless.

## Group 6 – Your call

| App | Question |
| --- | --- |
| Audacity 4.0 beta.2 | Still testing the beta? Betas on a production PC can change file formats |
| Shure Wireless Workbench | Do you manage Shure wireless mics from this PC? |
| kdenlive | You have Premiere Pro and DaVinci Resolve. Do you still use it? |
| Standard Notes | You use Obsidian. Do you still need it? |
| Python 3.9.13, PyCharm 2022.3 | Do any scripts need 3.9? Python 3.12 is installed |
| Synology Assistant | The NAS is no longer a backup target. Do you still manage it from here? |
| NDI 5 Runtime | Keep if OBS or another app sends or receives NDI |
| HandBrake 1.3.3 | Old (2020). Update to the current version or remove |
| Microsoft Power Automate Desktop, To Do, Teams | Keep only if used |

## Keep

- **AV:** OBS, Blackmagic Desktop Video and RAW, DaVinci Resolve and its control panels, Elgato 4K Capture Utility and HD60 Pro driver, Stream Deck, Yamaha DM3 Editor and Steinberg USB driver, Adobe CC 2024 apps and Media Encoder, VLC, EarTrumpet.
- **Hardware:** iCUE 5 and VHID drivers, NVIDIA driver, App, PhysX and HD Audio, Intel chipset, ME and RST/Optane console, Realtek LAN, PowerChute.
- **Development:** Git, glab, VS Code, PowerShell 7, Python 3.12 and launcher, .NET 8, Podman CLI, WSL (Rocky 10 runs Docker), Notepad++, HxD.
- **Security and remote:** Yubico tools, Gpg4win/GnuPG, Tailscale, RustDesk.
- **Utilities:** 7-Zip, Everything, TeraCopy, Greenshot, Revo Uninstaller (use it for the removals), FileZilla Pro, Chrome, Firefox, Edge, Microsoft 365, OneDrive, Obsidian, e-Sword.
- **Never remove:** the Microsoft Visual C++ redistributables (all years). Apps depend on them.

## Suggested order (not done)

1. Do the removals in the same session as the 001 Phase 2, not before a Sunday. Make a restore point first.
2. Do groups 1 and 2 first, then reboot and test the G-keys, fans, capture cards and DM3.
3. Then groups 3–5. Use Revo Uninstaller (Moderate scan) to clear leftovers.
4. Answer the group 6 questions, then remove whatever you don't need.

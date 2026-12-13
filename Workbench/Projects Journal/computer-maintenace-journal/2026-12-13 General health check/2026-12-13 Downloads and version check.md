# Downloads: General health plan
Checked 2026-12-13. **Downloaded** CrystalDiskInfo, Samsung Magician, PowerChute and OBS to `c:\ifc-projects\computer-maintenance\2026-12-13 iCUE and Stream Deck investigation\Downloads` (hashes are in README-downloads.md there). Nothing is installed yet.
- Samsung Magician is **not installed** on this PC; I checked. Run CrystalDiskInfo first. Try Magician only if CrystalDiskInfo can't read the drive, and expect Magician to miss the drive too while RST RAID mode is on.

| # | Item | Installed | Latest | Download | Needed? |
|---|------|-----------|--------|----------|---------|
| 1 | CrystalDiskInfo (ZIP, no install) | — | **9.9.5** (2026/11/15) | https://crystalmark.info/en/download/ | Yes, to check SSD health |
| 2 | PowerChute Serial Shutdown | 1.3.0.301 | **1.6.1** (26 Nov 2026) | https://www.se.com/us/en/download/document/SPD-PCSS_WIN_EN/ (pcss.zip) | Yes, fixes the service errors |
| 3 | OBS Studio | 32.2.2 | **33.0.3** (Nov 22, 2026) | https://github.com/obsproject/obs-studio/releases/tag/33.0.3 or https://obsproject.com/download | Optional |
| 4 | Samsung Magician | — | 7.1.1 (from filename) | — | **Skip.** It can't see the drive in RST RAID mode. Use CrystalDiskInfo |
| 5 | BIOS | 1621 | **1621** is the latest stable | — | No. Use "Load Optimized Defaults" only. Skip the 1806 beta |
| 6 | Intel RST driver | 18.36.1.1016 | ASUS lists 18.6.1.1016 | — | **No.** You already have a newer one. Never install Intel's RST 20.x/21.x packages (12th Gen+ only); the boot drive depends on this driver |
| 7 | Intel ME driver | 2406.5.5.0 | ASUS lists 2124.100 | — | No. Yours is newer; don't downgrade |
| 8 | Realtek LAN | 10.50.511.2021 | ASUS 1168.27.50.919 (2025/12/31) | https://www.asus.com/supportonly/prime%20z490-p/helpdesk_download/ | Optional. No network faults point to it |
| 9 | NVIDIA, Blackmagic 14.5, Elgato HD60 | current | — | — | No. Don't touch the capture chain |
| 10 | 240 GB SSD | — | — | none | No software needed |

## Release notes: what matters here
- **CrystalDiskInfo.** Supports "Intel RAID and NVMe". The history lists "Added Intel RST NVMe RAID support" (8.7.0) and "Improved Intel RST NVMe support" (9.0.0). It should read the 960 EVO's SMART data. Use the ZIP so nothing is installed.
- **PowerChute 1.6.1.** Supports Windows 11 and Back-UPS. The page has no upgrade notes. Write down your shutdown settings, uninstall 1.3, then install 1.6.1.
- **OBS 33.0.3:**
  - CEF browser engine jumps 127 → 150. The notes say: "report any new weirdness… with browser sources."
  - Plugins have a new folder layout. Your Stream Deck plugin (`obs-plugins\64bit\StreamDeckPlugin`) will load with a **Legacy** tag until OBS 34.0 (about Aug 2027).
  - Safe Mode no longer starts WebSocket.
  - 33.0.2 crashed at startup on some older CPUs; 33.0.3 fixes that.
- **BIOS 1806 beta** (Jan 2026): microcode and security updates, but it's labeled beta. Not worth the risk on the production machine.

## Conflicts and cautions
1. **OBS 33 isn't needed for any fix.** The runaway recording is a **setting** fix in 32.2.2. If you update anyway, do it early in the week, keep the 32.2.2 installer for rollback, then test the Stream Deck OBS buttons and your browser sources.
2. **BIOS defaults reset.** BitLocker is **off** on C:, so there's no recovery-key prompt. Set the Q-Fan curves for Chassis #3/#4 *after* the reset, not before, or the reset wipes them.
3. **Use official sources only.** Skip MajorGeeks, Softpedia and other mirrors.

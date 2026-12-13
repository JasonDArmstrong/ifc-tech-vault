---
serial: "002"
date: 2026-12-13
machine: AV workstation (ASUS PRIME Z490-P, i9-10900, built 2020)
topic: general health check (everything except iCUE/Stream Deck)
status: investigation complete – no changes made – plan awaiting approval
---

# 002 General health check

> [!info] Scope
> Read-only sweep of event logs, OBS logs, storage, drivers, power settings, crashes, and startup apps, done while OBS was recording. **Nothing was changed.** Some checks need an administrator session and are listed at the end.
> iCUE / Stream Deck / Armoury Crate / Razer / AI Suite are covered in [[001 iCUE and Stream Deck investigation]].
> Details: `c:\ifc-projects\computer-maintenance\2026-12-13 General health check\technical-findings-2026-12-13-general-health.md`

## Update – Speccy export + backup check

> [!danger] Two new high-priority findings
> 1. **No working backup since May 2025.** The weekly task "Audacit_ Weekly_Backup_2025" (Sundays 7 PM) runs `C:\Scripts\audacity_backup.cmd`, but **C:\Scripts no longer exists**, so it fails every week. The last backup log (5/25/2025) shows rclone to the NAS (192.168.10.5, `/mnt/pool/IFC/2025_Audacity`) reporting 45 files missing.
> 2. **The PC is overclocked.** The base clock is 102.6 MHz (should be 100) and all cores run at 4.82 GHz (Intel spec all-core: 4.6 GHz). The RAM runs at 2735 MT/s as a side effect. This most likely explains the weekly corrected CPU errors. It's probably the doing of ASUS AI Suite's auto-tuning or a BIOS "AI Overclock" setting, and **removing AI Suite may not undo it**.

Other Speccy facts:
- **SSD health can't be read**: SMART is hidden because the drive runs in Intel RST "RAID" mode. Try Samsung Magician or CrystalDiskInfo.
- **The recovery partition is almost full** (115 MB free of 999 MB). That's likely why the Windows Recovery update failed.
- **Hyper-V is running** (Docker / Podman). That's unusual on a live AV machine and can add audio/video latency.
- Temperatures are fine (CPU 43 °C, board 36 °C, GPU 54 °C).

**Plan additions (not done):**
- [ ] **BIOS (same visit as Q-Fan and the BIOS update):** Load Optimized Defaults → BCLK 100 MHz, no AI Overclock / Multi-Core Enhancement beyond Intel limits → RAM: XMP (DDR4-3000) or 2933. Then watch whether the WHEA errors stop.
- [ ] **Backup:** rebuild the backup (script + rclone config, or another tool). Cover **Audacity projects and OBS recordings**, make it report failures, and do a test restore. Check that the NAS at 192.168.10.5 is reachable from 192.168.5.x.
- [ ] **SSD:** read its health with Samsung Magician / CrystalDiskInfo.
- [ ] **Recovery partition:** enlarge it (or rebuild WinRE). Do this only after a backup exists.
- [ ] Decide whether Docker Desktop / Podman (and Hyper-V) belong on this PC.

**Questions:** answered below.

> [!note] JD's answers (same day) – supersede the backup and Docker items above
> - **Backups do exist:** audio is copied to USB **every day** (manual), sermons are uploaded to **SermonAudio**, and Obsidian goes to **GitHub**. The NAS is **not** a target anymore (the VPN attempt didn't work).
>   → The failing task "Audacit_ Weekly_Backup_2025" is a leftover. Plan: **disable or delete it** (no other action).
>   → Remaining gap: no backup of the Windows install itself (system image) – optional, low priority.
> - **New 240 GB SSD** goes in within the next few weeks. Plan: make it the **OBS recording drive** (recordings are ~1 GB/hour at the current settings, so 240 GB is plenty). That removes the "recording fills C:" risk; still turn off "Keep recording when stream stops".
> - **Docker is used a lot** → Hyper-V stays. Drop the Docker/Podman/Hyper-V item.

---

## Bottom line

The hardware looks healthy: no disk, USB, network, or graphics errors in 60 days, and both capture cards and the DM3 work. **The real risks are around recordings:**

1. 🔴 **A recording ran away and filled the drive.** On Wednesday 10/28 the stream was stopped at 8:04 PM, but OBS kept recording for **~17.8 hours** until C: filled at 12:47 PM the next day. Cause: OBS has **"Keep recording when stream stops" = ON** (together with "Record automatically when streaming").
2. 🔴 **Everything lives on one 9-year-old 500 GB SSD.** Windows, the apps, and every live recording are on a single Samsung 960 EVO (2017 model) with 111 GB free. A full disk or a failed drive mid-service means a lost recording. Its wear level couldn't be read without admin. No backup was evident.
3. 🟠 **The CPU logs a corrected error about once a week** (5 "internal parity" errors on different cores since 10/29). Windows corrected them, but the BIOS is from 2021 and the RAM runs at an odd 2733 MHz. Worth a BIOS update and a check of the memory settings.

Smaller items: USB power-saving is on (risky for the USB DM3), Elgato Studio crashes twice a day in the background, there's only one DNS server, the UPS shutdown service misbehaves, and some startup apps are for devices no longer connected.

## Findings by priority

| #   | Priority   | Finding                                                                                                                               | Evidence                                                                                    |
| --- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| 1   | 🔴 High    | OBS keeps recording after the stream stops → 17.8 h runaway recording filled C: (10/28→10/29)                                         | OBS log: "Recording stopped because of low disk space"; `KeepRecordingWhenStreamStops=true` |
| 2   | 🔴 High    | Single 500 GB SSD (Samsung 960 EVO, ~2017) for OS + recordings; no second drive; wear unknown                                         | Only one physical disk; OBS path `C:\Users\AudioTech\Videos`                                |
| 3   | 🔴 High    | No backup of the system or recordings found; restore-point storage keeps hitting its limit                                            | Volsnap 36 ×6                                                                               |
| 4   | 🟠 Medium  | CPU corrected "internal parity" errors ~weekly; BIOS 1621 (2021); RAM (DDR4-3000 kit) running at 2733 MHz                             | WHEA-Logger 19 ×5                                                                           |
| 5   | 🟠 Medium  | USB selective suspend enabled (Windows may power down USB ports, incl. the DM3)                                                       | High-performance plan, USB suspend = on                                                     |
| 6   | 🟠  Medium | DM3 fails to start when OBS opens before the mixer is on (recovers by itself in 15–40 s)                                              | OBS: "Failed to activate … 88890004" 11/22, 11/29                                           |
| 7   | 🟠 Medium  | APC UPS shutdown service (PowerChute) crashes / doesn't stop cleanly – unsure whether the PC would shut down safely in a power outage | SCM 7031 ×3, 7043 ×15                                                                       |
| 8   | 🟡 Low     | Elgato Studio background task crashes twice daily (9–10 AM and 9–10 PM) since 8/8                                                     | 72 crashes, `Elgato.Studio` package                                                         |
| 9   | 🟡 Low     | Single DNS server (router); 7 lookup timeouts, incl. `webcast-cloud.sermonaudio.net`                                                  | DNS-Client 1014                                                                             |
| 10  | 🟡 Low     | Startup apps for devices that aren't connected: Logitech Options, Focusrite Notifier; also Podman Desktop and other extras            | Run keys vs. USB devices                                                                    |
| 11  | 🟡 Low     | Old drivers: Intel RST storage (2021), Realtek network (2021), Elgato Sound Capture (2016)                                            | Driver list                                                                                 |
| 12  | 🟡 Low     | Bonjour network plug-in blocked by Windows ~700×/90 d; WinRE update failed once                                                       | Code Integrity 3033, WinREAgent 4502                                                        |
| –   | ⚪ Ignore   | Windows App Runtime reinstalled 196× (Store quirk), DCOM 10016 warnings, OBS "AMF"/"NVIDIA Effects" messages                          | Noise                                                                                       |

**Healthy:** stream quality (≤ 49 skipped frames per service, 0.0 %, only 2 brief disconnects on 10/28), GPU and NVENC, both capture cards, the network adapter, and the disk controller (no errors).

## Remediation plan (NOT done – for approval)

### A. Protect recordings (do first)
- [ ] **OBS:** Settings → Advanced → Recording → turn **off** "Keep recording when stream stops", so Stop Streaming also stops the recording. Make sure the Sunday routine still stops the recording at the right moment. (Alternative: leave it on and set an output timer to auto-stop at, e.g., 3 hours.)
- [ ] **Add a dedicated recording drive** (e.g. a 1–2 TB SATA or NVMe SSD; the Z490-P has free M.2/SATA ports) and point OBS's recording path to it. The OS drive then can't be filled by a recording.
- [ ] **Backup:** decide where finished recordings go (NAS / external drive / cloud) and set up a system image backup for the OS drive.
- [ ] Admin check of the SSD's wear %, media errors, and temperature. If wear is high, plan to replace the OS drive.

### B. Hardware stability
- [ ] Update the BIOS (PRIME Z490-P, currently 1621) from the ASUS support site. Do it in the same BIOS visit as the Q-Fan setup from the iCUE plan. Note: a BIOS update resets BIOS settings, so photograph the current settings first.
- [ ] In the BIOS, check the memory: either enable XMP (DDR4-3000) cleanly or set the default 2933/2666. Avoid the odd 2733.
- [ ] Afterwards, watch WHEA-Logger events. If they continue or increase, run a memory test.

### C. Audio reliability
- [ ] Power plan → USB settings → **USB selective suspend = Disabled**.
- [ ] Sunday habit: **turn the DM3 on before opening OBS**. If OBS was opened first, wait for the Mic/Aux meter to come alive before starting.

### D. Power protection
- [ ] Check PowerChute: is it set up for the APC UPS, and does a simulated outage trigger a clean shutdown? Fix or reinstall PowerChute if not.

### E. Cleanup (low priority)
- [ ] Uninstall Elgato Studio if unused (it's the source of the twice-daily crashes).
- [ ] Remove startup entries for absent devices: Logitech Options, Focusrite Notifier. Review Podman Desktop, Adobe CC autostart, Blackmagic updater, and Elgato Game Capture HD (2020 legacy app).
- [ ] Uninstall Bonjour if nothing needs it.
- [ ] Add a secondary DNS server (on the router or the network adapter).
- [ ] Update the Realtek network and Intel RST drivers from ASUS / Intel.
- [ ] Increase restore-point storage (e.g. 5–10 % of C:) after the recording drive is added.

### F. Finish in an admin session
- [ ] SSD SMART data · restore points and shadow storage · `reagentc /info` (Windows Recovery) · time sync status.

## Questions for JD
1. Where do recordings go after posting? Is there any backup of them or of the PC?
2. Is **Elgato Studio** used for anything? (Probably not; the capture cards use 4K Capture Utility and Blackmagic.)
3. Is the Logitech device and the Focusrite Scarlett gone for good?
4. Was the RTX 3060 Ti that iCUE remembers from 2024 in this PC? It now has a GTX 1660 SUPER.
5. On the Wednesday-night recording: should the recording always stop with the stream, or do you sometimes record longer than you stream?

## Downloads and version check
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

### Release notes: what matters here
- **CrystalDiskInfo.** Supports "Intel RAID and NVMe". The history lists "Added Intel RST NVMe RAID support" (8.7.0) and "Improved Intel RST NVMe support" (9.0.0). It should read the 960 EVO's SMART data. Use the ZIP so nothing is installed.
- **PowerChute 1.6.1.** Supports Windows 11 and Back-UPS. The page has no upgrade notes. Write down your shutdown settings, uninstall 1.3, then install 1.6.1.
- **OBS 33.0.3:**
  - CEF browser engine jumps 127 → 150. The notes say: "report any new weirdness… with browser sources."
  - Plugins have a new folder layout. Your Stream Deck plugin (`obs-plugins\64bit\StreamDeckPlugin`) will load with a **Legacy** tag until OBS 34.0 (about Aug 2027).
  - Safe Mode no longer starts WebSocket.
  - 33.0.2 crashed at startup on some older CPUs; 33.0.3 fixes that.
- **BIOS 1806 beta** (Jan 2026): microcode and security updates, but it's labeled beta. Not worth the risk on the production machine.

### Conflicts and cautions
1. **OBS 33 isn't needed for any fix.** The runaway recording is a **setting** fix in 32.2.2. If you update anyway, do it early in the week, keep the 32.2.2 installer for rollback, then test the Stream Deck OBS buttons and your browser sources.
2. **BIOS defaults reset.** BitLocker is **off** on C:, so there's no recovery-key prompt. Set the Q-Fan curves for Chassis #3/#4 *after* the reset, not before, or the reset wipes them.
3. **Use official sources only.** Skip MajorGeeks, Softpedia and other mirrors.

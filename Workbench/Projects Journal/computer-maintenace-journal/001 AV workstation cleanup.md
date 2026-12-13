---
serial: "001"
date: 2026-12-13
machine: AV workstation (ASUS PRIME Z490-P, i9-10900, built 2020)
topic: iCUE + Stream Deck fix, health check, app cleanup
status: main work done; open items below
---

# 001 AV workstation cleanup

Combined summary of the 2026-12-13 investigations (iCUE/Stream Deck, general health, installed apps) and the work done.

## Key facts

- **There is no Elgato Stream Deck hardware.** The Stream Deck app drives the six G-keys on the Corsair K55 through iCUE.
- **G-keys died because of a startup race at login.** Stream Deck gave up before iCUE was ready. Fix: Stream Deck now starts from the scheduled task **Stream Deck delayed start**, 90 s after login.
- **The BIOS reinstalls the ASUS updater** (`AsusUpdateCheck`, via WPBT) at every boot until the BIOS option is turned off.
- **The PC is overclocked** (BCLK 102.6 MHz, 4.82 GHz all-core, RAM at 2733). This is the likely cause of the weekly corrected CPU (WHEA) errors.
- **OBS "Keep recording when stream stops" is on.** It caused a 17.8-hour runaway recording that filled C: on 10/28.
- Backups: audio goes to USB daily, sermons to SermonAudio, Obsidian to GitHub. The NAS is no longer used.

## Done 2026-12-13

- **iCUE 5.54.46:** clean reinstall. One `CorsairLLAccess` driver, no "(1)" folder, Commander CORE detected.
- **Stream Deck 7.6.1:** clean reinstall plus the delayed-start task. It sees the "Corsair G6 Keyboard".
- **ASUS:** AI Suite 3 (Cleaner tool), Armoury Crate and its leftover services, drivers and tasks removed.
- **Razer Synapse:** removed by hand, because its uninstaller was broken (error -1).
- **Adobe:** all apps and Creative Cloud removed with Adobe's silent `Setup.exe` uninstaller (no sign-in needed).
- **Apps:** JD removed 32 programs and 9 Store apps (126 → 94 programs).
- **e-Sword 15.2:** the normal setup kept failing (error 1603) because its Bible fonts were in use. It installed from the MSI with Restart Manager disabled. The fonts update at the next reboot.
- `CorsairCpuIdService` crashed once at boot (12:18) and recovered. If it repeats, look at the NVIDIA driver or the BIOS defaults.

## Open items

### JD

- [ ] Stream Deck → Preferences → General: turn **off** "Start Stream Deck when computer starts".
- [ ] Rebuild the G-keys, or restore `c:\ifc-projects\computer-maintenance\keep\Stream Deck - 2026-12-13-09-15-51.streamDeckProfilesBackup` (Preferences → Profiles → Backup → Restore).
- [ ] Set the iCUE lighting and the Commander CORE (H150i Pro) fan and pump curves.
- [ ] Test 3–4 cold boots: the G-keys should work without restarting anything.

### BIOS visit (one trip, in this order)

- [ ] **Load Optimized Defaults.** This removes the overclock.
- [ ] RAM: XMP (DDR4-3000) or 2933.
- [ ] Advanced → Onboard Devices Configuration → **"Download & Install ARMOURY CRATE app" = Disabled**.
- [ ] Q-Fan curves for Chassis #3 and #4. Set them after the defaults reset, or the reset wipes them.
- [ ] Stay on BIOS 1621. Skip the 1806 beta.
- [ ] Afterwards, watch whether the WHEA errors stop.

### Recording safety

- [ ] OBS → Settings → Advanced → Recording: turn **off** "Keep recording when stream stops".
- [ ] New 240 GB SSD → make it the OBS recording drive.
- [ ] Power plan: **USB selective suspend = Disabled** (protects the DM3 connection).
- [ ] Habit: turn the DM3 on before opening OBS.
- [x] SSD health checked 2026-12-13 with CrystalDiskInfo:
  - **Good (94 %)**, with 0 media errors and the spare area at 100 %.
  - 39.4 TB written, against Samsung's 200 TB rating.
  - 23,019 power-on hours and 69 unsafe shutdowns.
  - 56 °C while streaming.
  - No replacement needed. Recheck about once a year.

### Claude, after the stream (approved)

- [ ] Delete the Adobe leftovers (about 1 GB of folders, plus the "Adobe Uninstaller" task). Back up the AppData Adobe folders first.

### Claude, awaiting approval

- [ ] ASUS/Razer leftovers:
  - `AsusUpdateCheck` (it came back via WPBT)
  - the orphaned `RzDev_0067.sys`
  - the unused ROG driver packages oem56 and oem18
  - the `DisableWpbtExecution=1` registry switch

### Lower priority

- [ ] PowerChute 1.3 → 1.6.1 (fixes the service errors). Note the shutdown settings first. The ZIP is in `keep\`.
- [ ] Delete the dead scheduled task `Audacit_ Weekly_Backup_2025`. `C:\Scripts` no longer exists.
- [ ] Optional app removals:
  - Logi Options+, Logi Web Connect
  - the HD60 (non-Pro) driver, Elgato Game Capture HD, Elgato Studio (it crashes twice a day)
  - Intel Graphics Experience, Bonjour
  - Audacity 3.0.0, Monosnap, Windows Terminal Preview, KB5001716
  - Process Hacker, Belarc, CPU-Z, Core Temp, WinDirStat 1.1.2
  - Npcap and USBPcap (orphaned now that Wireshark is gone)
  - the unused Store apps (Mixed Reality, 3D Viewer, Solitaire, Weather, Maps, People, Mail/Calendar, Clipchamp, Xbox, Get Help, Feedback Hub)
- [ ] Never remove the Visual C++ redistributables.
- [ ] Recovery partition is nearly full (115 MB free), so the WinRE update failed. Fix it later.
- [ ] Add a secondary DNS server. Raise the restore-point storage after the new SSD goes in.
- [ ] Monitor UDP port exhaustion after several days of uptime.
- [ ] OBS 33 is optional and not needed for any fix. If you update, test the Stream Deck OBS buttons and the browser sources.

---
serial: "001"
date: 2026-12-13
machine: AV workstation (ASUS PRIME Z490-P, i9-10900, built 2020)
topic: iCUE + Stream Deck problems
status: investigation complete – no changes made – plan awaiting approval
---

# 001 iCUE and Stream Deck investigation

> [!info] Scope
> Read-only investigation. I read the Windows event logs (System, Application, Code Integrity, Winlogon), the iCUE and Corsair service logs, the Stream Deck logs, installed software, drivers, and USB device history. **Nothing on the PC was changed.**
> Detailed evidence: `c:\ifc-projects\computer-maintenance\2026-12-13 iCUE and Stream Deck investigation\technical-findings-2026-12-13-icue-streamdeck.md`. Log copies are in `c:\ifc-projects\computer-maintenance\2026-12-13 iCUE and Stream Deck investigation\evidence\`.

## Update – after JD's answers (same day)

> [!success] Revised conclusion
> JD: *Stream Deck does see the G-keys. Closing both apps, then starting **iCUE first and Stream Deck second**, makes it work. Armoury Crate isn't needed. Stream Deck Mobile was only for testing.*
>
> **The main problem is the startup race at login, not a setting.** At sign-in about eight hardware/RGB programs start within roughly 40 seconds, and Stream Deck starts from its own startup entry alongside iCUE (logs today: Razer + Armoury Crate 09:15:16 → iCUE 09:15:37 → Stream Deck 09:15:50). ASUS AI Suite III also starts at logon. Corsair's CPU-ID service crashed during that window today. The two logs look the same in the broken state (login) and the working state (manual restart at 09:29): Stream Deck connects to iCUE and sees the G-keys both times. So the failure is in delivering key presses, and neither app logs individual presses. That's why the only fix that works is starting the apps one at a time after the system settles.
>
> - Finding 1 below (iCUE "key interception not allowed") is **downgraded**. It's refused in the working state too, so it isn't the cause. Leave it alone.
> - Finding 2 (Stream Deck gives up after ~2½ min) is part of the same startup-timing weakness.
> - Finding 3 (broken iCUE install, two Corsair drivers) and the hardware-software pile-up are the most likely reasons iCUE is unstable during that crowded first minute.
> - Stream Deck Mobile: not in use, so ignore it.

### Revised plan (supersedes the plan further down) – NOT done, awaiting approval

**Phase 0 – Safety net:** restore point, back up `%APPDATA%\Corsair\CUE5\` + export iCUE profiles, confirm the Stream Deck backup in `BackupV3`, note the H150i fan/pump curves.

#### Phase 1 – Fix the startup order (directly targets the symptom; easy to undo)

- [ ] Stop Stream Deck from starting with Windows (Stream Deck Preferences → General → "Start Stream Deck when computer starts" off; this removes its Run entry).
- [ ] Start it with a delay after iCUE instead: a Task Scheduler task at logon of AudioTech with a **90-second delay** running `"C:\Program Files\Elgato\StreamDeck\StreamDeck.exe" --runinbk`.
- [ ] Test across 3–4 cold boots: G-keys should work without the manual restart.
- Interim workaround for Sundays (already your habit): quit both → start iCUE → wait until its tray icon is ready → start Stream Deck.

#### Phase 2 – Remove Armoury Crate (JD: not needed)

- [ ] Uninstall with ASUS's **Armoury Crate Uninstall Tool** (the normal uninstall leaves services and drivers behind). That removes Armoury Crate, the Aura/LightingService components, and their hardware drivers.
- [ ] **ASUS AI Suite III → remove**, after moving fan control to the BIOS. JD uses it only for fan speed. Fan layout found in the Corsair sensor log:
  - **Commander CORE** (H150i Pro pump + 3 radiator fans) → already controlled by **iCUE**.
  - **Motherboard headers: Chassis fan #3 and #4** → iCUE can show their speed but **cannot control** them on this ASUS board.
  - Before uninstalling: note the current AI Suite (Fan Xpert) settings for those two fans → reboot into BIOS (Del) → **Advanced Mode → Monitor → Q-Fan Configuration** (or EZ Mode → Q-Fan Control) → set curves for the chassis fans to match → save, boot, check the speeds in iCUE's sensor view.
  - Then uninstall AI Suite III from Apps. If it won't uninstall cleanly, use ASUS's removal utility from the PRIME Z490-P support page.
- [ ] **Razer Synapse → remove** (JD doesn't remap the DeathAdder). Uninstall "Razer Synapse" from Apps, plus any leftover Razer entries (Razer Central, Razer Game Manager) → reboot. Check that the `Razer Synapse Service` and `Razer Game Manager Service` services are gone. The mouse keeps working as a standard mouse; its DPI and lighting may fall back to the built-in defaults.
- Expect the motherboard RGB to fall back to the BIOS default once Armoury Crate is gone.

**Phase 3 – Clean iCUE reinstall** (as in the original Phase 3 below): fixes the "(1)" folder, the two Corsair drivers, and the missing files. Do it after Phase 2 so nothing else holds the hardware.

**Phase 4 – Monitor:** port exhaustion after several days of uptime, WHEA corrected errors, and Bonjour (uninstall it if nothing uses it now that Mobile is out).

---

## Bottom line (original analysis – see update above)

**This PC has no Elgato Stream Deck hardware. The "Stream Deck" here is the six G-keys on the Corsair K55 RGB keyboard, passed through iCUE.** (Windows has never seen an Elgato Stream Deck on this install. The Stream Deck app's only device is "Corsair G6 Keyboard", plus a Stream Deck Mobile profile that has never connected.)

So Stream Deck only works when iCUE is healthy and willing to hand over the keys. Right now three things break that link:

1. **iCUE is set to refuse Stream Deck's key control.** Every Stream Deck start logs *"request control failed: Key interception is not allowed (iCUE settings)"*. The iCUE setting behind it (`ExclusiveEventsListeningEnabled`) is **off**. It was **on** in a July 2025 copy of the config, and it most likely reset during the iCUE reinstall on **2026-06-28**.
2. **Stream Deck stops trying to reach iCUE after about 2½ minutes.** If iCUE isn't ready by then, the G-keys stay dead until Stream Deck is restarted. iCUE isn't ready when Windows auto-signs-in and locks the screen after a restart, or while iCUE is still loading or updating. This happened 12/6–12/9. It's also probably why you quit and relaunched Stream Deck at 9:29 this morning.
3. **The iCUE install is broken.** The 6/28 upgrade couldn't remove the old folder, so iCUE now runs from `Corsair iCUE5 Software (1)`, with missing files. **Two copies of Corsair's kernel hardware driver are loaded at once** (one from the old 2024 folder). iCUE gets "access denied" on its own driver at every start.

Contributing factors:

- **Three RGB/hardware suites compete for the same hardware:** Corsair iCUE, ASUS Armoury Crate/Aura, and Razer Synapse, with about five low-level hardware drivers between them. Corsair's CPU-ID service crashed at boot this morning, the first time on record, while the ASUS services were starting.
- **Network port exhaustion:** Windows ran out of UDP ports 18 times since October, always after several days of uptime. The local connection between iCUE and Stream Deck depends on those ports.

## Evidence timeline

| When | What happened |
| --- | --- |
| 2020-10-25 | K55 RGB first detected by iCUE (original build) |
| 2025-07-13 | iCUE config still has key control for Stream Deck **enabled** |
| **2026-06-28** | iCUE upgrade/reinstall installs into new "(1)" folder; old driver left behind and still loading; Stream Deck 7.4.2 installed the same day. Settings appear reset (consent re-prompted 09:13). |
| 2026-10-18 → 12-06 | 19 network port exhaustion events |
| Every session since | Stream Deck: "Key interception is not allowed (iCUE settings)" |
| 2026-12-06 18:43 | Manual restart → Windows auto-signs-in and locks at 18:44:04 → iCUE SDK never starts → Stream Deck gives up after 9 tries (18:47) → G-keys dead until 12/9 |
| 2026-12-13 09:15 | Login. Corsair CPU-ID service crashes during boot hardware scan, recovers 09:16 |
| 2026-12-13 09:29 | iCUE window opened; Stream Deck quit and relaunched; reconnects at 09:29:26 (key control still refused) |

## Remediation plan (original – superseded by "Revised plan" at top)

> [!warning] Timing
> Don't do any of this before or during a service or recording. Do it on a weekday with time to test. Each phase is a stopping point: test the G-keys and Stream Deck actions before moving on.

### Phase 0 – Safety net

- [ ] Create a Windows restore point.
- [ ] Back up `%APPDATA%\Corsair\CUE5\` (iCUE profiles and settings). In iCUE, also export the K55 and Commander CORE profiles.
- [ ] Confirm the latest Stream Deck backup exists in `%APPDATA%\Elgato\StreamDeck\BackupV3\` (one was made today, 09:15).
- [ ] Note your current fan/pump curves for the H150i Pro (Commander CORE) in case a reinstall resets them.

### Phase 1 – Turn key control back on (most likely fix, 5 minutes)

- [ ] In iCUE 5, open **Settings** and find the option that lets Stream Deck / third-party apps take exclusive control of device keys. It sits in the integrations area; the exact wording varies by iCUE version. Turn it **on**.
- [ ] Quit and relaunch Stream Deck.
- [ ] **Verify:** the newest `%APPDATA%\Elgato\StreamDeck\logs\StreamDeck.log` should **not** contain "Key interception is not allowed". Press each G-key and confirm its Stream Deck action fires.

### Phase 2 – Make startup reliable (addresses the "dead until restarted" problem)

- [ ] Update Stream Deck 7.4.2 → 7.6.1 (offered at every start since at least today). The newer version may reconnect better; this hasn't been checked.
- [ ] Turn **off** *Settings → Accounts → Sign-in options → "Use my sign-in info to automatically finish setting up after an update"*. Apps will then start only when someone actually signs in.
- [ ] Optionally, delay Stream Deck's auto-start by about 60 seconds so iCUE is ready first (a scheduled task at logon with a delay, instead of Stream Deck's own "start with Windows").
- [ ] **Operator habit for Sundays:** if the G-keys don't work, quit Stream Deck from the tray and start it again. That's enough to recover.

### Phase 3 – Clean reinstall of iCUE (fixes the duplicate folder and double driver)

- [ ] Uninstall iCUE (and the iCUE VHID drivers if offered) → **reboot**.
- [ ] Check that both `CorsairLLAccess…` driver services are gone. Remove any leftover service entry, then delete the orphaned `C:\Program Files\Corsair\Corsair iCUE5 Software\` folder → **reboot**.
- [ ] Install the current iCUE 5 fresh. It should land in `Corsair iCUE5 Software` with no "(1)".
- [ ] Restore profiles, turn key control back on (Phase 1), check fan/pump curves.
- [ ] **Verify:** iCUE log no longer shows "Failed to open CorsairLLAccess driver" or missing `ffprobe`/preset files, and exactly one `CorsairLLAccess` service exists.

### Phase 4 – Reduce RGB software conflicts (decide what you need)

- [ ] Decide whether ASUS Armoury Crate/Aura is needed. It only drives motherboard RGB on this PC (the Aura LED controller). If not, remove it with ASUS's Armoury Crate Uninstall Tool. If yes, turn off its control of Corsair devices.
- [ ] Decide whether Razer Synapse is needed for the DeathAdder. If you don't remap that mouse, uninstall it.
- [ ] Remove old CPUID driver leftovers (`cpuz152`, `cpuz158` service entries pointing to `C:\Windows\temp`).

### Phase 5 – Monitor (after fixes)

- [ ] After about 4–5 days of uptime, check which process holds the most UDP ports. If port exhaustion comes back, that process is the leak.
- [ ] Check whether Bonjour is needed (likely installed with iTunes or old Elgato software). Windows blocks its network plug-in about 700 times in 90 days; uninstall it if nothing uses it.
- [ ] Keep an eye on WHEA corrected CPU errors (5 in 60 days). Not urgent, but note whether they increase.

## Questions for JD (answered – see update at top)

1. When the problem happens, what exactly do you see? G-keys doing nothing, the Stream Deck app showing no device, iCUE lighting or fans misbehaving, or something else? The logs show the issues above, but you didn't describe the symptom.
2. Do you use **Stream Deck Mobile** on a phone or tablet? It's configured but has never connected in the retained logs.
3. Is the ASUS Armoury Crate / Aura software needed for anything (motherboard RGB)?

## Unrelated issues spotted (separate follow-ups)

- `backgroundTaskHost.exe` crashes about twice a day (`biwinrt.dll`).
- The shadow-copy (restore point) storage limit on C: is too small (Volsnap 36).
- Windows Recovery Environment update failed once (WinREAgent 4502).
- The PowerChute (APC UPS) service doesn't shut down cleanly.
- Elgato Studio crashed twice a day 9/27–10/4 (none since).

## Downloads and version check

Checked 2026-12-13. **Downloaded** to `c:\ifc-projects\computer-maintenance\2026-12-13 iCUE and Stream Deck investigation\Downloads` (hashes are in README-downloads.md there). Nothing is installed yet.

- I found the AI Suite 3 Cleaner: **UninstallAI3Tool 1.00.04** (2022/02/15), in the Z490-P **Windows 10** utilities list.
- `Install iCUE.exe` is a web installer, so it needs internet during the install.

| # | Item | Installed | Latest | Download | Needed? |
| --- | --- | --- | --- | --- | --- |
| 1 | iCUE Removal Tool | — | 1.0.0.105 | <https://www.corsair.com/us/en/s/downloads> ("Download iCUE remover") | Yes, Phase 3 |
| 2 | Corsair iCUE 5 | 5.54.46 | **5.54.46** (Nov 17, 2026) | <https://www.corsair.com/us/en/s/downloads> → "Download for Windows" | Yes. Same version, a fresh copy for the clean install |
| 3 | Elgato Stream Deck | 7.4.2 | **7.6.1** | <https://www.elgato.com/downloads> | Yes, after iCUE is reinstalled |
| 4 | Armoury Crate Uninstall Tool | AC Service 6.5.14 | **2.4.3.0** (2026/10/14) | <https://www.asus.com/supportonly/Armoury%20Crate/HelpDesk_download/> | Yes, Phase 2 |
| 5 | AI Suite 3 Cleaner | AI Suite 3.01.10 | not listed | <https://www.asus.com/support/faq/1012780> (download from the PRIME Z490-P "Drivers & Utilities" page; may sit under **Show all** or the Win10 list) | Yes, Phase 2 |
| 6 | Razer Synapse | 3.8.1030 | — | No download needed. Uninstall in Settings → Apps | — |
| 7 | BIOS | 1621 | **1621** is the latest stable | — | No. Do NOT install the 1806 **beta** |

### Release notes: what matters here

- **iCUE 5.54.46.** You already have the latest version. The last 3 releases fixed nothing for the K55, Commander CORE or Stream Deck G-keys. 5.49.34 (Aug 2026) patched the LLAccess driver. Reinstalling the same version is still the fix, because the problem is the broken "(1)" folder and the duplicate drivers.
- **iCUE Removal Tool.** The link downloads a `.tar` file. Extract it, then run it **before** reinstalling iCUE.
- **Stream Deck 7.5.0** (Jun 30, 2026): *"Stream Deck now claims only the keys on connected CORSAIR devices that have actions assigned."* This helps your G-key setup.
- **Stream Deck 7.6** (Sep 2026): reduces the load spike from scanning installed apps, plus Neo/plugin features. Elgato's help site blocked automated reading, so I could not confirm the full 7.6.1 notes.

### Conflicts and order changes

1. **Order change for Phase 2:** set BIOS Q-Fan → **AI Suite 3 Cleaner** → **Armoury Crate Uninstall Tool** → reboot. The AI Suite Cleaner keeps the components it shares with Armoury Crate when Armoury Crate is present. Running the Armoury tool last removes those leftovers.
2. If you can't find the AI Suite 3 Cleaner, uninstall AI Suite 3 in Settings → Apps. Then run the Armoury Crate Uninstall Tool, which also cleans up the shared ASUS services.
3. Do iCUE before Stream Deck: removal tool → reboot → install iCUE → then update Stream Deck to 7.6.1.
4. Keep the Stream Deck 90-second delayed start (Phase 1). No release note says the startup race was fixed.
5. No conflicts found between iCUE 5.54.46 and Stream Deck 7.6.x.

## Execution – 2026-12-13 clean uninstall

JD asked for a clean uninstall of iCUE and Stream Deck, rebuilding the keys afterwards.

### Done

- **Backup** saved to `c:\ifc-projects\computer-maintenance\2026-12-13 iCUE and Stream Deck investigation\backup-before-uninstall\`:
  - all iCUE and Stream Deck AppData folders
  - HKCU registry exports
  - the latest Stream Deck profile backup, `Stream Deck - 2026-12-13-09-15-51.streamDeckProfilesBackup`. You can restore it in Stream Deck → Preferences → Profiles → Backup → Restore, or rebuild the keys by hand.
- **Uninstall script** written: `...\2026-12-13 iCUE and Stream Deck investigation\uninstall\Remove-iCUE-StreamDeck.ps1`. It repeats Corsair's own iCUE Removal Tool 1.0.0.105 cleanup list:
  - removes both `CorsairLLAccess` drivers, the VHID drivers, the Corsair services, registry keys, both program folders and the shortcuts
  - uninstalls Stream Deck
  - moves all user data into `backup-before-uninstall\moved-out\` instead of deleting it
  - refuses to run while OBS is open
  - reboots after 2 minutes; a one-time startup task then removes the folders that were locked until the reboot

### Result (after JD ran the script and rebooted, 11:48)

- Stream Deck: uninstalled by its MSI (exit 0).
- iCUE: the MSI uninstall returned 1605 (not registered as an MSI), so the script removed it using Corsair's Removal Tool list instead:
  - 8 services deleted, including **both** `CorsairLLAccess` drivers
  - the VHID drivers uninstalled
  - both program folders, the registry keys and the shortcuts removed
  - user data and `C:\ProgramData\Corsair` moved into `backup-before-uninstall\moved-out\`
- Checked after the reboot: no Corsair or Stream Deck uninstall entries, services, driver packages, processes or Run entries are left. The K55 and Commander CORE now run on standard Windows drivers.
- Leftovers:
  - an empty `C:\Program Files\Corsair` folder, which the iCUE reinstall will reuse
  - the post-reboot cleanup task never got created (`schtasks` quoting error). It wasn't needed, because nothing was locked.

### Reinstall – done 2026-12-13 12:00

- **iCUE 5.54.46** installed fresh to `C:\Program Files\Corsair\Corsair iCUE5 Software`, with **no "(1)" folder**.
  - **One** `CorsairLLAccess` driver, pointing at the correct folder.
  - The Commander CORE is detected.
  - The "load failed" lines in the new log are for empty user data (fresh profile), which is expected.
- **Stream Deck 7.6.1** installed (MSI exit 0). It connects to iCUE (SDK 4.0.19) and sees the **Corsair G6 Keyboard**.
- **Delayed start:** Stream Deck's own Run entry was removed. A scheduled task, **Stream Deck delayed start**, now launches `StreamDeck.exe --runinbk` 90 s after JD logs in.
- Scripts and logs are in `...\2026-12-13 iCUE and Stream Deck investigation\uninstall\`.

### To do (JD)

- [ ] Stream Deck → Preferences → General: turn **off** "Start Stream Deck when computer starts". Otherwise it adds its own Run entry back.
- [ ] Rebuild the G-key actions. To restore the old setup instead, use the profile backup in `backup-before-uninstall\`.
- [ ] Set the iCUE lighting and fan/pump curves for the Commander CORE (H150i Pro).
- [ ] Test 3–4 cold boots: the G-keys should work without restarting anything.
- [ ] Next: Phase 2 (Armoury Crate, AI Suite, Razer) and the 003 removals.

## Execution – 2026-12-13 Phase 2 (ASUS and Razer removal)

- **AI Suite 3:** removed with AI Suite 3 Cleaner 1.00.04.
- **Armoury Crate:** JD had already uninstalled it. The Armoury Crate Uninstall Tool found nothing left to remove. (The first time, it closed at once because it wasn't started from its own folder.)
- **Razer Synapse:** the Razer uninstaller failed with error -1. It hands the Synapse removal to `RazerSynapse4-Web-v4.0.503.exe`, which isn't on the PC. The script `Remove-Razer-Manual.ps1` removed it by hand instead:
  - 4 services, including the `RzDev_0067` kernel driver
  - 9 Razer driver packages
  - the program folders and the 2.6 GB installer cache in `C:\Windows\Installer\Razer`
  - the registry keys, the Apps entry and the Start-menu folder
  - The mouse now runs on the standard Windows driver.
- **ASUS leftovers:** `Remove-ASUS-Leftovers.ps1` removed:
  - `AsusUpdateCheck` (the service the BIOS installs, which reinstalls Armoury Crate)
  - the `AsIO2` and `GLCKIO2` boot-time kernel drivers
  - ASUS Update Helper and the ArmouryDevice entry
  - 5 ASUS scheduled tasks
  - the ASUS program folders
- **Backups:** registry exports, plus the Razer and ASUS ProgramData and AppData folders, are in `backup-before-uninstall\razer\` and `backup-before-uninstall\asus\`.
- **Reboot:** cancelled at JD's request at 12:14. The deleted drivers stay in memory until the next reboot, which is harmless.

### Still to do

- [ ] Reboot when convenient, then check that no ASUS or Razer services come back.
- [ ] On the BIOS visit:
  - Advanced → Onboard Devices Configuration → **"Download & Install ARMOURY CRATE app" = Disabled**
  - Load Optimized Defaults (overclock, from 002)
  - Q-Fan curves for Chassis #3/#4

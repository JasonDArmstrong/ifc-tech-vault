# Downloads: iCUE and Stream Deck plan
Checked 2026-12-13. **Downloaded** to `c:\ifc-projects\computer-maintenance\2026-12-13 iCUE and Stream Deck investigation\Downloads` (hashes are in README-downloads.md there). Nothing is installed yet.
- I found the AI Suite 3 Cleaner: **UninstallAI3Tool 1.00.04** (2022/02/15), in the Z490-P **Windows 10** utilities list.
- `Install iCUE.exe` is a web installer, so it needs internet during the install.

| # | Item | Installed | Latest | Download | Needed? |
|---|------|-----------|--------|----------|---------|
| 1 | iCUE Removal Tool | — | 1.0.0.105 | https://www.corsair.com/us/en/s/downloads ("Download iCUE remover") | Yes, Phase 3 |
| 2 | Corsair iCUE 5 | 5.54.46 | **5.54.46** (Nov 17, 2026) | https://www.corsair.com/us/en/s/downloads → "Download for Windows" | Yes. Same version, a fresh copy for the clean install |
| 3 | Elgato Stream Deck | 7.4.2 | **7.6.1** | https://www.elgato.com/downloads | Yes, after iCUE is reinstalled |
| 4 | Armoury Crate Uninstall Tool | AC Service 6.5.14 | **2.4.3.0** (2026/10/14) | https://www.asus.com/supportonly/Armoury%20Crate/HelpDesk_download/ | Yes, Phase 2 |
| 5 | AI Suite 3 Cleaner | AI Suite 3.01.10 | not listed | https://www.asus.com/support/faq/1012780 (download from the PRIME Z490-P "Drivers & Utilities" page; may sit under **Show all** or the Win10 list) | Yes, Phase 2 |
| 6 | Razer Synapse | 3.8.1030 | — | No download needed. Uninstall in Settings → Apps | — |
| 7 | BIOS | 1621 | **1621** is the latest stable | — | No. Do NOT install the 1806 **beta** |

## Release notes: what matters here
- **iCUE 5.54.46.** You already have the latest version. The last 3 releases fixed nothing for the K55, Commander CORE or Stream Deck G-keys. 5.49.34 (Aug 2026) patched the LLAccess driver. Reinstalling the same version is still the fix, because the problem is the broken "(1)" folder and the duplicate drivers.
- **iCUE Removal Tool.** The link downloads a `.tar` file. Extract it, then run it **before** reinstalling iCUE.
- **Stream Deck 7.5.0** (Jun 30, 2026): *"Stream Deck now claims only the keys on connected CORSAIR devices that have actions assigned."* This helps your G-key setup.
- **Stream Deck 7.6** (Sep 2026): reduces the load spike from scanning installed apps, plus Neo/plugin features. Elgato's help site blocked automated reading, so I could not confirm the full 7.6.1 notes.

## Conflicts and order changes
1. **Order change for Phase 2:** set BIOS Q-Fan → **AI Suite 3 Cleaner** → **Armoury Crate Uninstall Tool** → reboot. The AI Suite Cleaner keeps the components it shares with Armoury Crate when Armoury Crate is present. Running the Armoury tool last removes those leftovers.
2. If you can't find the AI Suite 3 Cleaner, uninstall AI Suite 3 in Settings → Apps. Then run the Armoury Crate Uninstall Tool, which also cleans up the shared ASUS services.
3. Do iCUE before Stream Deck: removal tool → reboot → install iCUE → then update Stream Deck to 7.6.1.
4. Keep the Stream Deck 90-second delayed start (Phase 1). No release note says the startup race was fixed.
5. No conflicts found between iCUE 5.54.46 and Stream Deck 7.6.x.

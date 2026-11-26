<div align="center">

# Soul Knight — R36S / RK3326 Port

**An experimental Linux-handheld compatibility and launcher project for Soul Knight.**

[![Platform](https://img.shields.io/badge/Platform-R36S%20%2F%20RK3326-7c3aed)](#supported-hardware)
[![Status](https://img.shields.io/badge/Status-Experimental-orange)](#project-status)
[![Game](https://img.shields.io/badge/Game%20version-4.3.8-blue)](#requirements)
[![Community](https://img.shields.io/badge/Community-Retro%20Horizon-5865F2)](https://discord.gg/sFnVPsZaAM)

*Maintained by JASH · Earlier port work credited to DLANOSER*

</div>

---

## Overview

This repository documents and develops the **Soul Knight porting project for Linux-based retro handhelds**, with the R36S and RK3326 handheld family as the primary target.

The project uses a launcher and extraction workflow to prepare the supported Android game package for the handheld environment. The repository is intended for the port-side scripts, configuration, compatibility work, testing notes, and release documentation.

The goal is to make the setup repeatable, improve device compatibility, document known issues, and collect useful reports from testers.

> **Important:** This is an experimental community project. A successful result on one handheld or firmware does not guarantee that it will work on every R36S clone or other device.

## Project status

| Area | Current report |
|---|---|
| R36S / dArkOS4Clones | Reported working; approximately 50–60 FPS in-game |
| RG35XX SP / muOS | Reported working |
| muOS v1.8 extraction changes | PC-tested in the v1.8 announcement; physical-device confirmation requested |
| Menu and transition freezes | Known issue; still under investigation |
| Online functionality | Not guaranteed; offline gameplay is the expected focus |

The results above are community-reported observations, not benchmark guarantees.

## Supported hardware

| Device | Operating system | Status | Notes |
|---|---|---|---|
| R36S | dArkOS4Clones | Reported working | 50–60 FPS in-game reported |
| RG35XX SP | muOS | Reported working | Please confirm v1.8 changes on-device |
| Other RK3326 handhelds | Varies | Untested / needs reports | Compatibility must be tested separately |

Different R36S boards, clones, firmware builds, controls, and GPU drivers may behave differently.

## Requirements

- A compatible Linux handheld with a supported firmware.
- **Soul Knight 4.3.8**, ARM64 (`arm64-v8a`) game package.
- Approximately **1.5 GB of free storage** for the first extraction.
- The port package from the project's release, when available.

### Game-version compatibility

- The current project notes target **Soul Knight 4.3.8**.
- The supplied v1.8 notes state that Soul Knight 5.x is not supported by this setup.
- ARM64 (`arm64-v8a`) is required by the current project notes.

The game package is not included in this repository. Use your own legally obtained copy.

## Installation

The following is the reported installation layout. Always check the instructions included with the exact release you are using.

1. Download the port release package.
2. Extract the port folder into the handheld's `roms/ports/` directory.
3. Place your own supported game package in:

   ```text
   roms/ports/soulknight/gamedata/
   ```

4. Open the **Ports** menu on the handheld.
5. Launch **Soul Knight**.
6. On first launch, allow the extraction process to complete. The first run can take longer than later launches.

### Updating from v1.8

The v1.8 project announcement instructs users to extract the update ZIP over the existing installation. It identifies these updated files:

```text
Soul Knight.sh
nxextract/nxextract.py
```

Back up the existing port folder before updating. Follow the release-specific instructions if they differ.

## Controls

The following mapping is from the project's supplied control notes.

| Handheld input | In-game action |
|---|---|
| D-pad / Left stick | Move |
| Right stick | Mouse cursor, aiming, and menu navigation |
| A | Attack |
| B | Escape / Back |
| X | Skill |
| SELECT + START | Exit |

### Additional control notes

- R1 / R3 tap input is available on supported configurations.
- L2 + R2 can swap D-pad and left-stick movement in the configurations that support it.
- On devices without a right stick, the supplied notes describe the `BC_CLICK_A=1` option in `soulknight/home/controls.conf` to let the A button tap menu items.

Control behavior may vary between devices and releases. Keep a backup before editing configuration files.

## Technical notes

The project notes reference the following port-side components:

| Component | Purpose |
|---|---|
| `Soul Knight.sh` | Port launcher |
| `nxextract/` | Extraction helper files used by the current setup |
| `nxextract/nxextract.py` | Extraction script referenced in the v1.8 update |
| `soulknight/home/controls.conf` | Reported control configuration location |
| `SoulKnight_LOG.txt` | Per-run log introduced in the v1.8 notes |

### v1.8 logging

The v1.8 update adds `SoulKnight_LOG.txt` beside the launcher on each run. When reporting a problem, include this log where possible.

For muOS testing, also include:
- muOS version
- handheld model
- SD-card format (FAT32 or exFAT)
- whether the issue happens on every launch or only the first launch after updating

## Performance and known issues

### Reported performance

R36S / dArkOS4Clones users reported approximately **50–60 FPS in-game**. This is a user report and may vary by device, firmware, scene, and configuration.

### Known issues

- Short freezes of approximately **0.5 seconds** have been reported in menus, at the portal, during character selection, and while switching levels.
- These freezes were still unresolved in the supplied v1.8 announcement.
- Virtual/touch controls remain visible. The announcement notes that hiding them would require a game-side patch.
- Aiming can be awkward when using touch-oriented controls.
- Online features are not guaranteed and may not work in this setup.
- The v1.8 muOS extraction changes were PC-tested, but physical muOS tester confirmation was still requested.

Please do not report an issue as fixed until it has been retested on the affected handheld.

## v1.8 changes

According to the supplied v1.8 project announcement:

- Fixed the setup screen restarting and slow extraction on every launch under the affected muOS setup.
- Changed the installed-file check so file timestamps are ignored on FAT/exFAT cards, where timestamps can change after reboot.
- Missing or truncated files are still intended to be detected.
- The first launch after updating may be slower once; later launches should be faster.
- Added `SoulKnight_LOG.txt` beside the launcher on every run.
- Updated `Soul Knight.sh` and `nxextract/nxextract.py`.

**Testing note:** The announcement said these changes were PC-tested and requested confirmation from muOS device testers.

## Testing and bug reports

When submitting a report, include as much of this information as possible:

| Field | Example / details |
|---|---|
| Device | R36S, RG35XX SP, etc. |
| Firmware | dArkOS4Clones / muOS and exact version |
| Game version | 4.3.8 |
| SD-card format | FAT32 / exFAT |
| Port version | Release number or commit |
| Problem location | Menu, portal, character selection, level transition, etc. |
| Reproduction steps | Exact steps before the issue |
| Log | `SoulKnight_LOG.txt`, if available |

Use the repository's **Issues** tab to report bugs or compatibility results. Remove personal information from logs before posting.

## Repository layout

The repository is intended to hold the port's own development files and documentation. As the source files are added, keep the layout understandable and document each component.

```text
-soul-knight-r36s/
├── .github/             # Issue and pull-request templates
├── docs/                # Installation, controls, and technical notes
├── nxextract/           # Permitted extraction helper files
├── port/                # Launcher and port-side configuration
├── tests/               # Test checklists and reports
├── compatibility/       # Device and firmware results
├── releases/            # Release notes and packaging information
├── README.md
├── CHANGELOG.md
└── CONTRIBUTING.md
```

Only add source code and tools that you have permission to redistribute. Do not add proprietary game files.

## Credits

- **DLANOSER** — credited for the earlier port work referenced in the v1.4 project announcement.
- **JASH** — repository maintainer, project documentation, and community coordination.
- **Community testers** — thanks to everyone who tests builds and submits logs and compatibility reports.

If you contribute code from another project, preserve its original license and attribution.

## Legal notice

Soul Knight and its game assets are the property of their respective rights holders. This repository is an independent community project and is not affiliated with or endorsed by the game's publisher or developer.

This repository does not distribute the game's APK, XAPK, APKM, OBB, proprietary libraries, or extracted game assets. Users must provide their own legally obtained game files.

## Community

- **Retro Horizon Discord:** https://discord.gg/sFnVPsZaAM
- **Issues and testing:** use the GitHub Issues tab.

---

<div align="center">

**Soul Knight R36S Port · Experimental community project**

</div>

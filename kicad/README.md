# KiCad projects

This folder holds one subfolder per board. The student who owns a board makes
its KiCad changes and commits them here. Claude reviews designs, and edits them only when asked.

## KiCad version

| Board | Schematic saved in | PCB saved in |
|---|---|---|
| `Current_Source/` | KiCad 10 (rev 2) | none yet (rev 1 board deleted 2026-12-01) |

- **On the bench PC:** KiCad 10.0.6 is the AppImage at `~/Applications/kicad-10.0.6-x86_64.AppImage`. The old system KiCad 7.0 program is no longer installed; only its library packages remain.
- **To open the charger** (run it from your own terminal, since it stays open):
  `~/Applications/kicad-10.0.6-x86_64.AppImage ~/FSAE_EV26/kicad/Current_Source/Current_Source_Schematic/Current_Source_Schematic.kicad_pro`
  - Put `eeschema` or `pcbnew` before the file name to open that editor directly.
  - Put `kicad-cli` before its arguments to run the command-line tools.
- Agree one version for the whole team before anyone upgrades (roadmap task I.4).
- Saving in a newer KiCad converts a file so older versions can't open it.

## Boards

### `Current_Source/`: supercap bank charger (roadmap C.4)

It's a 10 A, 72 V-limited buck converter that charges the capacitor bank from the battery pack.

Where it came from:

- Copied on 2026-12-01 from `Citrus-Racing/EV-Documentation`, `Schematics/Current_Source/`, at commit `50f4251`. That repo holds the history before the copy.
- It was copied unchanged, except that `fp-lib-table` now uses a path relative to the project (`${KIPRJMOD}/../Citrus_Current_Source.pretty`). The old absolute path only worked on one person's computer.
- The backups, lock file, footprint cache, Freerouting files, Gerber job and `sch_data.json` (an export) were left out.

Opening it:

- Open `Current_Source_Schematic/Current_Source_Schematic.kicad_pro` in KiCad 10.
- The project symbol library `Citrus_Charger.kicad_sym` (listed in the project's `sym-lib-table`) holds the MP9488, which isn't in KiCad's own libraries.
- The other symbols are KiCad 10 library parts.
- `Citrus_Current_Source.pretty/` holds rev 1's custom footprints. Rev 2 doesn't use them yet.

### Rev 2 schematic (drawn 2026-12-01)

Claude drew it at the advisor's request. It shows the parts the board should use, not the soldered prototype.

- **Power stage:** a synchronous buck. An IRS2008S drives two IRFB4227PBF MOSFETs through 10 Ω gate resistors. The inductor is a CPER3231-101MC (100 µH). Current is sensed by an ACS770LCB-050B, and an MBR20200CTG blocking diode feeds the bank.
- **Input:** a PV-15A10F fuse and a P6KE120A TVS.
- **Supplies:** 12 V comes from the pack through an MP9488 high-side buck. JP1 disconnects it so the board can be bench-tested from J3. A 7805 makes 5 V.
- **Protection:**
  - LM393 comparators detect overcurrent (about 17.6 A) and overvoltage (VBANK about 76 V). Either one sets a 74HC74 latch.
  - The driver's SD line is wired-OR, and it's off unless the Nano drives EN high. The latch, the MANUAL STOP switch or the Nano can each turn it off.
- **Controller:** an Arduino Nano (5 V). Program it only through a USB isolator.
- **Notes on the sheet:** trip-point maths and Nano pin assignments.
- **Spec field:** every part has a hidden `Spec` field (dielectric, ratings, part number) that shows up in BOM exports.

Status:

- The connections were checked against the design with KiCad's netlist export, and ERC is clean. It hasn't had the advisor review (roadmap C.4f).
- **There's no PCB yet.** The rev 1 `.kicad_pcb` was deleted on 2026-12-01 because it didn't match rev 2. It's still in git history, in commit `3c5d94e` and earlier. Start the rev 2 layout fresh once the schematic is approved.
- Footprints are filled in for standard parts only. The electrolytics, film capacitors, inductors, fuse holder, ACS770 and terminal blocks still need footprints chosen to match the parts bought.

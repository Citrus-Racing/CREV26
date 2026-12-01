# KiCad projects

This folder holds one subfolder per board. The student who owns a board makes
its KiCad changes and commits them here. Claude reviews designs but doesn't edit them.

## KiCad version

| Board | Schematic saved in | PCB saved in |
|---|---|---|
| `Current_Source/` | KiCad 10 | KiCad 9 |

- The bench PC has KiCad 7.0, which can't open these files.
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

- Open `Current_Source_Schematic/Current_Source_Schematic.kicad_pro`.
- The custom footprints are in `Citrus_Current_Source.pretty/`.
- There's no symbol library file. The custom symbols live only inside the schematic, which opens fine, but they can't be placed in another design until they're exported to a `.kicad_sym`.

**Out of date.** It still shows the PIC16F1769 version and the old transistors
and inductor. The soldered prototype uses an IXFP60N25X3M MOSFET and a Codaca
CPER3231-101MC inductor, and its controller is changing (C.4a, C.4b).

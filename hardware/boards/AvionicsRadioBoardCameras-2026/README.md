# AvionicsRadioBoardCameras-2026

2026 avionics radio board: an ATSAMD21 with an E22-900MM22S LoRa module and SMA antenna connector.

## Contributors

SaiCharan Challapalli

## Status

**The four-layer PCB layout is complete and needs review before fabrication.**

## Description

2026 avionics radio board: an ATSAMD21 (QFN-48) with an E22-900MM22S LoRa module and SMA antenna connector.

- Open [AvionicsRadioBoardCameras-2026.kicad_pro](AvionicsRadioBoardCameras-2026.kicad_pro) in KiCad 10.
- [Single-sheet schematic](AvionicsRadioBoardCameras-2026.kicad_sch) and [PCB layout](AvionicsRadioBoardCameras-2026.kicad_pcb)
- Board size: 49.67 × 30.74 mm
- `libs/`: the board's own symbols, footprints and 3D models
  - `ABS07-32.768KHZ-T/`: crystal symbol and footprints, with its STEP
  - `easyeda2kicad/`: parts imported with easyeda2kicad (E22-900MM22S symbol; footprints for the 8x8 mm inductor,
    mini-USB, SMA connector, SDA01H1SBD switch and the E22 module), with their 3D models
- `3d-models/` contains the earlier board's STEP export. It does not match this layout.
- [settings/](settings/) preserves the earlier two-layer setup. The current four-layer setup is in the project and PCB files above.

## Manufacturing

- Layers: 4 (F.Cu, In1.Cu, In2.Cu, B.Cu)
- Thickness: 1.6062 mm
- Surface finish: not set in the board stackup
- Minimum trace/space: 0.15 mm / 0.15 mm
- Default net class trace/space: 0.25 mm / 0.15 mm
- Power net class trace/space: 1.0 mm / 0.2 mm
- Manufacturer: not chosen yet

## Layout Review

Please check the power and ground planes, antenna routing, and connector clearances. Run KiCad's electrical and design rule checks and confirm that the PCB matches the schematic.

## Revision History

| Version | Date | Changes |
|---|---|---|
| v1.0.0 | 2026-11-05 | Added to this repo (in development, unrouted) |
| v2.0.0 | 2026-12-21 | Completed the four-layer PCB layout and routing. Review pending before fabrication. |

# AvionicsRadioBoardCameras-2026 board settings

This KiCad 10 snapshot comes from [the original board project](https://github.com/AerospaceNU/nuli-avionics-pcbs/tree/3c14aa2dd69c65720f34b17e3a3d3c7454c2e01e/hardware/boards/AvionicsRadioBoardCameras-2026) at `3c14aa2d`.

Keep the two files together. In the destination PCB Editor, open **Board Setup → Import Settings from Another Board…**, select the [settings PCB](AvionicsRadioBoardCameras-2026-settings.kicad_pcb) and choose the settings to replace. The matching [project file](AvionicsRadioBoardCameras-2026-settings.kicad_pro) holds the design rules, net classes and routing presets. See [KiCad's import instructions](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html#importing_settings) for details.

The PCB contains only setup data. It has no footprints, nets, routing, zones or outline. Running DRC on this empty board reports a missing outline. Run design checks on the destination board after import.

## Stackup and layers

The board is **1.6 mm thick** with two signal copper layers, `F.Cu` and `B.Cu`. The source has no explicit `stackup` block. Copper thickness, dielectric materials and thicknesses, and surface finish are unspecified.

The PCB retains all 24 layer entries with their original IDs, types and display names.

| Group | Layer names |
| --- | --- |
| Copper | F.Cu, B.Cu |
| Adhesive and paste | F.Adhes, B.Adhes, F.Paste, B.Paste |
| Silkscreen and mask | F.SilkS, B.SilkS, F.Mask, B.Mask |
| Drawing and documentation | Dwgs.User, Cmts.User, Eco1.User, Eco2.User |
| Outline and margin | Edge.Cuts, Margin |
| Courtyard and fabrication | F.CrtYd, B.CrtYd, F.Fab, B.Fab |
| User | User.1, User.2, User.3, User.4 |

Vias are tented on both sides. Mask expansion is 0 mm. The full `setup` section includes mask, via treatment and plot settings.

## Routing and design rules

All dimensions below are in millimetres. The only net class is `Default`. There are no explicit net assignments or matching patterns.

| Setting | Board minimum | Default net class |
| --- | ---: | ---: |
| Track width | 0.20 | 0.20 |
| Copper clearance | 0.00 | 0.20 |
| Via diameter / through drill | 0.50 / 0.30 | 0.60 / 0.30 |
| Microvia diameter / drill | 0.20 / 0.10 | 0.30 / 0.10 |
| Via annular width | 0.10 | — |
| Copper to board edge | 0.50 | — |
| Hole clearance | 0.25 | — |
| Hole to hole | 0.25 | — |

The default differential pair uses 0.20 mm tracks, a 0.25 mm gap and a 0.25 mm via gap. The separate preset lists for track widths, via sizes and differential pairs are all empty.

The project file preserves the complete `board.design_settings` section, including rule severities, defaults, teardrops and tuning settings, along with `net_settings` and `tuning_profiles`. There are no DRC exclusions and the source project has no custom `.kicad_dru` file.

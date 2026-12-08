# eink-pcb

ESP32-S3 driver board for a 24-pin, 0.5 mm SPI e-paper panel, assembled by JLCPCB (Economic PCBA, top side only).

![3D render](docs/render-3d.jpg)

## Layout

| Path | What's in it |
|---|---|
| `eink-pcb.kicad_pro` / `.kicad_sch` / `.kicad_pcb` / `.kicad_dru` | KiCad 9 project, schematic, board and JLCPCB design rules |
| `JLCImport.kicad_sym`, `JLCImport.pretty/`, `JLCImport.3dshapes/` | Project library imported from LCSC/EasyEDA with the JLCImport plugin. Keep these at the top level: the plugin always imports there. |
| `fp-lib-table`, `sym-lib-table` | Project library tables |
| `production/` | JLCPCB order files from the Fabrication Toolkit plugin: Gerber zip, `bom.csv`, `positions.csv` |
| `datasheets/` | Datasheet index for every part (`datasheets/README.md`) |
| `docs/` | Renders and notes |

## Opening the project

Needs these KiCad plugins from the Plugin and Content Manager:

- **JLCPCB KiCad Library** (CDFER) – most passives, buttons, USB-C and SS34 symbols, footprints and 3D models
- **Fabrication Toolkit** – regenerates `production/`
- **JLCImport** – imports LCSC parts into the project library (use the Project destination)

## Ordering

Regenerate `production/` with Fabrication Toolkit, then upload `production/eink-pcb.zip`, `bom.csv` and `positions.csv` to JLCPCB.

## Not tracked

KiCad auto-backups (`eink-pcb-backups/`, `production/backups/`), per-user view state (`*.kicad_prl`), caches and exported STEP files are ignored by git; regenerate them in KiCad.

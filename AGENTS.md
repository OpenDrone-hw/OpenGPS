# OpenGPS

Planned GPS board for the OpenDrone line. There is no schematic, layout or
chosen GNSS module: `hardware/board.*` is the empty template project. The open
questions are in [README.md](README.md); do not describe the board as designed.

## Repo

| | |
|---|---|
| KiCad project | `hardware/board.kicad_pro`, empty template |
| Root schematic | `hardware/board.kicad_sch` |
| Board | `hardware/board.kicad_pcb`, 6 layers, 1.6 mm |
| Design rules | `hardware/board.kicad_dru` |

## Parts and datasheets

- **Proven shared parts:** filter the `Boards` column of `hardware/KiCad-Library/PARTS-USED.md` for `OpenGPS` to get this repository's proven shared-part view.

## Environment

```sh
# schematic and board checks
kicad-cli sch erc hardware/board.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/board.kicad_pcb

# netlist, for scripted analysis
kicad-cli sch export netlist --format kicadsexpr -o /tmp/board.net hardware/board.kicad_sch
```

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.

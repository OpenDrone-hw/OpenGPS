# OpenGPS

Planned GPS board for the OpenDrone line. There is no schematic, layout or
chosen GNSS module: `hardware/board.*` is the empty template project. The open
questions are in [README.md](README.md); do not describe the board as designed.

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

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

The [Board rules](#board-rules) at the end of this file apply, a CI-checked copy of the [hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules) section. Only what differs for this board is listed here.

## Board rules

The same in every board repository, checked in CI. Edit only in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules).

- **Never text-edit** `.kicad_sch`, `.kicad_pcb` or `.kicad_dru`. Use KiCad or
  the pcbnew API. kicad-skip loses KiCad 10 content: use a full S-expression
  parser, `kicad-cli sch upgrade --force`, then an ERC and netlist diff.
- **Close KiCad** before a script writes: it overwrites files on save and
  reads the library tables only at start.
- **Agents edit metadata only** (part numbers, datasheet links, text
  variables). They never change nets, wiring, routing, placement, footprints
  or a value that changes the circuit: a person does that by hand.
- **One person holds a layout at a time.** KiCad files do not merge: claim it
  on Discord first.
- **Run ERC and DRC** before every pull request, DRC with
  `--schematic-parity --refill-zones`. A new finding type or a higher count
  needs review before merge.
- **Project-local libraries only.** Place parts from `hardware/KiCad-Library`
  first (`PARTS-USED.md`), else import into `hardware/lib` with
  `<hardware-tooling>/hardware/kicad/import_part.py`, never raw `easyeda2kicad` output. A library update is its own reviewed commit, then DRC.
- **No suppliers, prices or quotes** in a repository.

On macOS `kicad-cli` is in `/Applications/KiCad/KiCad.app/Contents/MacOS/` and
`KPY`, KiCad's Python, is
`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`.
`<hardware-tooling>` is a checkout of Incutec hardware tooling.
Full guide: [CONTRIBUTING](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md).

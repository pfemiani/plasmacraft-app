---
name: plasmacraft
description: Turn drawings (DXF, SVG, STEP or 3MF sheet metal parts, PNG/JPG pictures, PlasmaCraft .pcraft projects) into checked G-code for a CNC plasma table (currently Langmuir CrossFire tables, through FireControl), using the plasmacraft command-line tool. Use when the user asks to cut, nest, quote, preview, simulate or check a plasma job, flatten a bent part, or make a part from a template.
---

# PlasmaCraft command-line tool

PlasmaCraft turns drawings into G-code for CNC plasma tables. It currently
targets Langmuir's CrossFire tables (programs for FireControl), tested on
a CrossFire Pro. The installed desktop app is also the
command-line tool: run it with a command first.

## Finding the tool

Use the first that works:

1. `pcraft` (`pcraft --version`): the short command PlasmaCraft sets up
   as it starts. On Windows it's `pcraft.cmd`, which a terminal waits for.
2. `plasmacraft`, if the user made a link by that name.
3. The app itself, with a command first:
   - Mac: `/Applications/PlasmaCraft.app/Contents/MacOS/plasmacraft-app`
   - Windows: `%LOCALAPPDATA%\Programs\PlasmaCraft\PlasmaCraft.exe`. It's
     a windowed program, so a terminal doesn't wait for it: pipe its
     output (`| Out-String` in PowerShell) so the shell waits.
   - Linux: the `PlasmaCraft-…-linux-x86_64.AppImage` file.

If none is found, ask the user to install PlasmaCraft and open it once.
Below, `plasmacraft` means whichever of these was found. Every command
takes `--json` for machine-readable output: prefer it when reading results.
`plasmacraft help COMMAND` lists a command's options.

## A typical job

```
plasmacraft materials                              # the material library: pick one by name
plasmacraft import part.dxf                        # units, size, layers, open paths
plasmacraft cut part.dxf -m "mild 14ga" -o part.nc # write the program; it is checked and simulated first
plasmacraft simulate part.nc --drawing part.dxf    # finished sizes vs the drawing; part.html plays it back
plasmacraft preview part.dxf -m "mild 14ga"        # part.svg: cut order, leads, rapids
```

- `cut` refuses to write a program that fails FireControl's rules or the
  simulation, and says why. Report the reason; don't work around it.
- If `import` reports open paths or gaps, say so: an open outline is cut
  on its line, with no kerf compensation or leads.
- If the drawing's units aren't in its header, ask, then pass
  `--dxf-units in|mm`.
- Layers with notes, dimensions or bend lines must not be cut:
  `--reference LAYER` (repeatable). Bend-line layers (`bends`, `BEND`,
  `bend_up`…) are reference already.
- When `simulate` or `cut` warns that the torch goes left of X0 or below
  Y0, tell the user to set the machine's origin at least that far in from
  the plate's corner.
- Material values marked `to_tune` are untested starting points: say so,
  and suggest a test cut to tune them.

## More commands

```
plasmacraft project part.dxf -m "mild 14ga"        # part.pcraft: drawing + cut settings in one file
plasmacraft cut part.pcraft                        # a project cuts with its recorded settings
plasmacraft layers part.pcraft --reference NOTES   # list or change a project's layer roles
plasmacraft params part.pcraft --set width=8       # list or change a project's parameters
plasmacraft cut part.pcraft --set width=8          # cut at another size without changing the file
plasmacraft template                               # part templates: base-plate, flange, gusset, washer, strap
plasmacraft template flange -m "mild 14ga" --set od=8
plasmacraft nest part.pcraft --sheet 24x24 --copies "part=12"   # nest copies on sheets (saved in the project)
plasmacraft cut part.pcraft -o part.nc             # nested: part.nc, part-sheet-2.nc, …
plasmacraft import bracket.step                    # a bent part, flattened: size, thickness, each bend
plasmacraft cut bracket.step -m "mild 14ga"        # cut the flat blank; bend lines are never cut
plasmacraft preview bracket.step -m "mild 14ga" --view bent     # the part in 3D, bent
plasmacraft jobsheet bracket.step -m "mild 14ga"   # PDF for the table and the press brake
plasmacraft quote part.pcraft -n 10                # cost and price for 10
plasmacraft import logo.png                        # a picture traced into cut shapes
plasmacraft check part.nc                          # any .nc against FireControl's rules
```

Overrides on `cut`/`preview`: `--kerf`, `--feed`, `--lead-in`,
`--lead-out`, `--pierce-delay`, `--pierce-height`, `--cut-height`,
`--corner-feed-pct`, `--units in|mm`. Use them only when the user asks.

## Safety

- Nothing above moves the machine. The user loads the `.nc` file into
  FireControl (or the PlasmaCraft app) and runs it themselves.
- **Never run `plasmacraft machine …`** (`jog`, `watch`, `thc-listen`)
  unless the user explicitly asks and says they are at the machine:
  `jog` moves it, and connecting restarts the controller.
- Write output beside the input, or where the user says; never overwrite
  a file the user didn't name without asking.

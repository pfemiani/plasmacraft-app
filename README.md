# PlasmaCraft

PlasmaCraft is CAD/CAM for CNC plasma tables: draw a part or open one, and
get a G-code program that's checked and simulated before it reaches the
table. It runs on Mac, Windows and Linux.

It currently targets Langmuir's CrossFire tables (programs for FireControl)
and has been tested on a CrossFire Pro; other tables are planned.

This repository holds the downloads: each version is a release under
[Releases](https://github.com/pfemiani/plasmacraft-app/releases). PlasmaCraft
is in beta: check what it makes before you cut.

![Designing a plate in PlasmaCraft: constraints, dimensions and the browser](images/design.png)

- [Install](#install)
- [Using PlasmaCraft](#using-plasmacraft)
- [iPhone and iPad remote](#iphone-and-ipad-remote)
- [AI assistants (MCP, command line and a skill)](#ai-assistants)
- [Updates](#updates)

## Install

Download the newest release from
[Releases](https://github.com/pfemiani/plasmacraft-app/releases), under
**Assets**:

- **Mac** (Apple silicon): download `PlasmaCraft-…-macos-aarch64.zip`, unzip
  it, and drag PlasmaCraft to Applications. It isn't signed with an Apple
  Developer ID yet, so the first time macOS refuses to open it: open
  **System Settings › Privacy & Security** and choose **Open Anyway**.
- **Windows** (64-bit): run `PlasmaCraft-…-windows-x86_64-setup.exe`. It
  installs for you alone, in `%LOCALAPPDATA%\Programs\PlasmaCraft`, without
  asking for an administrator. The installer isn't signed yet, so
  SmartScreen may warn first: **More info › Run anyway**.
- **Linux** (x86-64): download `PlasmaCraft-…-linux-x86_64.AppImage`, make it
  executable (`chmod +x`), and run it from wherever you keep it.

Test builds are marked **Pre-release**. Once installed, PlasmaCraft
updates itself (see [Updates](#updates)).

## Using PlasmaCraft

PlasmaCraft has two workspaces, the tabs at the top left: **Design**, for
the part, and **Cut**, for the job that cuts it. The strip along the
bottom shows each step from drawing to G-code (Drawing › Toolpath ›
FireControl check › Simulation) passing or not.

### Design

Start a drawing with **File › New**, or **File › Open** one:

- **DXF or SVG** drawings, from any CAD or drawing program;
- **STEP or 3MF** files of a bent sheet metal part (from Fusion,
  SolidWorks and the like), flattened into the blank to cut, with its bend
  lines;
- a **PlasmaCraft project** (`.pcraft`), which keeps the drawing with its
  cut settings;
- a **G-code program** (`.nc`, `.tap`, `.gcode`) from PlasmaCraft or
  another CAM, to check and play back.

**File › Trace Image…** turns a PNG or JPG (a logo, a silhouette) into
outlines to cut, and **File › New from Template** starts a base plate,
flange, gusset, washer or strap at the sizes you give.

Draw with the ribbon's tools, as in Fusion: lines, polylines, rectangles,
circles, arcs, slots, text, bolt circles and hole patterns, with fillets,
trim, offset, mirror and the combine tools. Type sizes as you draw
(fractions work). **Dimension** and **Constrain** hold the drawing to its
sizes, and **Parameters** (at the bottom of the browser) name a size once,
like `width = 6`, to use in any field. **Flange** and **Bend Line** draw
sheet metal that bends, and **Preview** shows it in 3D, flat or bent.

The **Browser** on the left lists the layers (each one cut, or reference
for notes, dimensions and bend lines), the parts, the constraints and the
cut order. The panel on the right is for the tool or shape in use.

### Cut

![The Cut workspace while a job runs: toolpath, machine panel and job settings](images/cut.png)

**Cut** shows the toolpath: the kerf, lead-ins and lead-outs, numbered
pierces and the moves between. On the right, **Job settings** have the
material (the built-in library covers mild steel, stainless and aluminium,
starting from a Razorweld 45 cutter), and this job's feed, kerf, heights, pierce delay,
leads and corner slowdown, plus the job's numbers, a **Quote** and any
warnings.

- **Simulate** runs the program through a model of the machine and checks
  the finished part against the drawing.
- **Post G-code** writes the program for FireControl. PlasmaCraft refuses
  to write one that fails FireControl's rules or the simulation, and says
  why.
- **Job sheet** and **Print** make a PDF for the table and the press
  brake: the part and its cut order, the settings, and each bend with the
  angle to bend to.
- **Layout: On sheets** (under Nesting in Job settings) nests copies of
  the parts on stock sheets, a program for each sheet; leftovers can be
  kept as remnants for the next job.
- **Preview** shows a sheet metal part in 3D, flat or bent.

![Nine parts nested on three sheets](images/nesting.png)

![A bent part in the 3D preview](images/preview-bent.png)

The material values are **starting points to tune**: make a test cut,
measure it, and adjust the kerf and feed for your table.

### At the machine

Load the `.nc` file into FireControl and run it there, or use the
**Machine** panel on the left of the Cut workspace: close FireControl,
pick the controller's port and **Connect**. The panel jogs the torch, sets
zero, touches off, runs the job (with a dry run that never fires the
torch), and keeps **STOP** in reach. Before cutting, check the warnings:
when the torch goes left of X0 or below Y0, set the origin at least that
far in from the plate's corner.

### From Fusion

PlasmaCraft has an add-in for Autodesk Fusion that puts a **Send to
PlasmaCraft** button in Fusion, in the **Make** panel of the Utilities and
Sheet Metal tabs. Select what to cut and click it: PlasmaCraft opens it as
a new project, ready for Cut.

- **Bodies** go as STEP, just the ones you selected, so sheet metal is
  unfolded in PlasmaCraft with the material's bend allowance, and the job
  sheet lists each bend.
- **A component** goes with all of its bodies; **a sketch** goes as DXF;
  with **nothing selected**, the whole design goes.
- A part comes in as Fusion's **Top** view shows it if it lies flat, or as
  the **Front** view shows it if it stands up (the **Right** view if it
  faces sideways).

What's sent is a temporary file, so the project opens unsaved: save it to
keep it. To install the add-in, choose **Help › Fusion Add-In…** in
PlasmaCraft and click **Install**, then restart Fusion (or run it from
Utilities › Add-Ins). PlasmaCraft's updates keep it up to date, and
**Remove** in the same place takes it out of Fusion. It works with Fusion
on a Mac (from 0.1.1-beta.7); Windows is to come.

## iPhone and iPad remote

A companion app watches the machine from your phone or iPad: it finds the
computers running PlasmaCraft on your network, pairs with one by six
digits, shows the job live with the torch following the path, and, if the
computer at the machine allows it, jogs, zeroes, runs, pauses and stops.
Designs can be sent between your devices, and the app opens PlasmaCraft
projects, DXF, SVG, STEP and 3MF files and G-code to look at.

The remote isn't available to download yet: it needs the App Store or
TestFlight, which will come later.

<p>
  <img src="images/iphone-devices.png" width="24%" alt="Devices: nearby computers, pairing and this device's settings">
  <img src="images/iphone-watch.png" width="24%" alt="Watching a job: the path, the torch, the readout and the controls">
  <img src="images/iphone-designs.png" width="24%" alt="Designs on the device">
  <img src="images/iphone-design.png" width="24%" alt="A design's toolpath">
</p>

## AI assistants

PlasmaCraft works with AI assistants such as Claude in two ways: as an
**MCP server**, which gives the assistant PlasmaCraft's tools directly,
and as a **command-line tool**, with a **skill** that teaches the
assistant to use it. Either way the assistant can import drawings, cut
them, check and simulate the programs, nest, quote and write playback
pages. Neither ever moves the machine: you load the program and run it.

The installed app is also the command-line tool, **`pcraft`**: open
PlasmaCraft once, then in a **new** terminal window type

```
pcraft help                                   # every command
pcraft materials                              # the material library
pcraft cut part.dxf -m "mild 14ga" -o part.nc
```

PlasmaCraft sets up `pcraft` itself as it starts (from 0.1.1-beta.6), and
because it runs the installed app, updates keep it current:

- **Mac** (the app in Applications): a link `~/.local/bin/pcraft`. If your
  shell doesn't already have `~/.local/bin` on its PATH, PlasmaCraft adds
  one marked line to `~/.zprofile` (`~/.bash_profile` for bash).
- **Windows:** `pcraft.cmd` in PlasmaCraft's folder, and that folder on
  your PATH (the installer does this too, and uninstalling undoes it).
- **Linux:** a link `~/.local/bin/pcraft` to the AppImage. Most systems
  have that folder on the PATH; if yours doesn't, the app's Log says so.

**Help › Command-Line Tool…** (in the File menu on Windows and Linux) shows
where it is, and **Remove** takes it away for good, until you choose
**Set Up** there.

The tool also answers to the app's full path, which is what AI assistants
are given below:

| | The app |
|---|---|
| Mac | `/Applications/PlasmaCraft.app/Contents/MacOS/plasmacraft-app` |
| Windows | `%LOCALAPPDATA%\Programs\PlasmaCraft\PlasmaCraft.exe` |
| Linux | the `PlasmaCraft-…-linux-x86_64.AppImage` file |

On Windows, use `pcraft` rather than `PlasmaCraft.exe` in a terminal: the
app is a windowed program, so a terminal doesn't wait for it and its
output comes after the next prompt.

### MCP server

`pcraft mcp --allow FOLDER` is an MCP server on stdin and stdout. It
reads and writes files only inside the folders given with `--allow` (repeat
it for more). Below, `~/PlasmaCraft` is the folder for your drawings and
programs; use your own.

**Claude Code:**

```
claude mcp add plasmacraft -- pcraft mcp --allow ~/PlasmaCraft
```

(or the app's full path in place of `pcraft`).

**Claude Desktop:** in **Settings › Developer › Edit Config**
(`claude_desktop_config.json`), then restart Claude:

```json
{
  "mcpServers": {
    "plasmacraft": {
      "command": "/Applications/PlasmaCraft.app/Contents/MacOS/plasmacraft-app",
      "args": ["mcp", "--allow", "/Users/you/PlasmaCraft"]
    }
  }
}
```

On Windows, the command is
`C:\\Users\\you\\AppData\\Local\\Programs\\PlasmaCraft\\PlasmaCraft.exe`
and the folder `C:\\Users\\you\\PlasmaCraft` (JSON needs the doubled
backslashes).

**Other MCP clients** (Cursor, VS Code, and the like): add a **stdio**
server whose command is the tool and whose arguments are
`mcp --allow FOLDER`.

Then ask, for example: "Cut bracket.dxf in 14 gauge mild steel and check
it matches the drawing", or "Nest 12 of flange.pcraft on a 24 × 24 sheet
and tell me what it costs".

### Command line and the skill

An assistant that can run commands (Claude Code, say) can use the tool
directly. [`skills/plasmacraft`](skills/plasmacraft/SKILL.md) is a skill
that teaches it how: finding the tool, a typical job, the commands, and
what never to run. To add it:

- **Claude Code:** copy the `skills/plasmacraft` folder into
  `~/.claude/skills/` (for you) or `.claude/skills/` in a project.
- **Claude apps:** zip the `plasmacraft` folder and upload it as a skill
  in Claude's settings.
- Other assistants: give them `SKILL.md` as instructions.

## Updates

Once installed, PlasmaCraft keeps itself up to date: it checks here when it
starts and once a day, and offers each new version in its title bar.
**File › Updates** (the app menu on a Mac) chooses **Stable** or **Beta**
(test builds too), and whether updates install automatically. An update
goes in while you work and is used from the next start, or now with
**Restart to update** (never while a machine is connected).

Each release's `stable.json` (or `beta.json`, on the `beta` release) lists
its downloads with their sizes and SHA-256, and is signed with minisign.
PlasmaCraft installs only what's signed with the key built into it.

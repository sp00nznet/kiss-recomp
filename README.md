# KISS Psycho Circus: The Nightmare Child — Static Recompilation

Static recompilation of **KISS Psycho Circus: The Nightmare Child** (Third
Law Interactive, 2000), a LithTech 2 first-person shooter, from its shipping
Windows binaries (the 1.13 patch) to native C. Every module that runs
Monolith's or Third Law's code is lifted to C with pcrecomp's own
disassembler and lifter, no IDA, and linked into one 32-bit host that calls
the real DirectDraw, DirectInput and Miles. No emulator, no wrapper DLLs. The
remaster draws the renderer's Direct3D 6 on the GPU (Direct3D 11) at any
resolution, widescreen, in a resizable window with pad support; `--classic`
keeps the original software renderer.

Built on the [pcrecomp](https://github.com/sp00nznet/pcrecomp) toolchain,
on its `main` branch. It started
from the [Shogo recomp](https://github.com/sp00nznet/shogo-recomp), the first
LithTech game; [docs/lithtech.md](docs/lithtech.md) says what carried over.

![The first level at 1920x1080 on the GPU, lightmapped, Hor+](docs/screenshots/remaster-level1.png)

## Getting Started

You need **your own copy**: the US CD's `Psycho` folder, patched to 1.13 with
the two official US patches ([docs/building.md](docs/building.md#the-game-folder)
says how). Nothing from the game is in this repository or downloaded for you;
everything is built on your machine from your copy.

### The setup scripts

1. Download this repository (the green **Code** button, then **Download ZIP**)
   and unzip it somewhere with 3 GB free.
2. Double-click **`Setup.cmd`** (`Setup.cmd -GameDir D:\Games\Psycho` skips
   the question, `-Yes` answers yes to every install).
3. Play with the **`KISS Psycho Circus`** shortcut in that folder (`build\kiss.exe --run`:
   the remaster; add `--classic` for the original renderer).

The script asks before installing anything (Python 3.10+, `pefile` and
`capstone`, git, the Visual Studio 2022 C++ Build Tools), clones pcrecomp
beside this folder, links your game folder
as `game`, and relocates, catalogs, lifts and builds the 8 modules into
`build\kiss.exe`; about 15 minutes once the tools are there. A rerun skips
finished steps; if it stops, it says why, and the details are in `setup.log`.
Building by hand is in **[docs/building.md](docs/building.md)**.

Windows only for now: there is no Linux or macOS build (the host is on
`native32`, which calls the real Windows DirectX), so there is no `setup.sh`.

## Status

**v0.2.0-dev.** A new game runs through the menus and the intro into the
first level, and the player moves, turns and jumps there, in the recompiled
code, drawn on the GPU at any resolution. Firing, the mouse and sound are
untried.

| Module | What it is | Functions |
|---|---|---|
| `client.exe` | the LithTech 2 engine | 4,857 |
| `d3d.ren` | the Direct3D renderer | 1,481 |
| `server.dll` | the local server | 2,813 |
| `cshell.dll`, `cres.dll` | the client game code and its resources | 8,476 + 100 |
| `object.lto`, `sres.dll` | the server game code and its resources | 9,846 + 100 |
| `cdaudio.dll` | Third Law's CD audio | 821 |


| Stage | State |
|---|---|
| Version recompiled | 1.13 (`client.exe` stamp `0x3A831A25`, February 2001), from the US CD + the 1.1 and 1.10-to-1.13 patches |
| Lift | 8 modules, 28,494 functions, 0 errors (pcrecomp `rtti.py` + `disasm32.py` + `lift32`, no IDA) |
| Host (`build/kiss.exe`, 32-bit, `native32`) | every import bound (dry run: 0 unresolved in all 8 modules); the generated C builds at `/Od` in under a minute |
| Boot: rez trees, the game DLLs, DllMains | works |
| Renderer: `d3d.ren`, windowed | **on the GPU**: its Direct3D 6 (`IDirect3D3`, `DrawPrimitive`, two texture stages) answered by pcrecomp's `gpu3d/d3d6` on Direct3D 11, at any resolution ([docs/remaster.md](docs/remaster.md)). `--classic`: Direct3D's RGB software rasterizer at 640x480, 16-bit (relaunched under `16BITCOLOR`) |
| Third Law logo, profile screen, main menu | works |
| New Game, difficulty, character select | works, driven by `--key` |
| First level | loads (`object.lto`); the in-engine intro plays (Madam Raven's crystal ball, captions) |
| Playing it | **moving, turning, jumping** in the first level, headless (`--key`, pcrecomp's synthetic DirectInput keyboard) on the GPU and on `--classic`. Firing and the mouse are untried |
| Window, pad | pcrecomp's presenter (`present_attach`): F10, F11/Alt+Enter, `kiss.ini`; an Xbox pad as KISS's default keys |
| Sound | Miles (`mss32.dll`); runs so far are muted (`+soundenable 0`) |
| Headless (`--headless --record out.mp4`) | works: a private desktop, the GPU picture offscreen (`--shot`, `--fps`), ffmpeg recording |
| Toolkit | pcrecomp `main` (with #240, gpu3d's second texture stage); Setup clones and checks it |
| Setup.cmd, launcher | Setup.cmd runs from a fresh clone to the shortcut (16 minutes on 2026-11-12, cloning pcrecomp-ingame itself; Python and the compiler were already there); the launcher is untested and there is no installer release |
| Conformance harness | none yet; the dry run (`build\kiss.exe`, no `--run`) is the only automatic check |
| netlab | recipe `kiss-recomp` (generated C at `/Od`), built on the farm (slot `kiss`); runs on the GPU testbox over ssh; no QA step yet |


[bringup.md](docs/bringup.md) is the log of each wall and its fix, and
[ROADMAP.md](ROADMAP.md) what comes next.

## What the remaster adds

| | |
|---|---|
| **The 3D on the GPU** | `d3d.ren`'s Direct3D 6 is answered by pcrecomp's `gpu3d/d3d6` on Direct3D 11, with its second texture stage: the world lightmapped in one pass, as on a multitexture card of 2000. In the first level on a Radeon RX 6700: 27-28 frames a second at 1920x1080, 35 at 640x480, where Direct3D's RGB software device managed 7-8 at 640x480 |
| **Any resolution** | the engine draws its 3D, HUD and text at the size you pick (`--res WxH`; by default 16:9 at 85% of your desktop); 2560x1080 and 3840x2160 run too |
| **Widescreen (Hor+)** | a wide screen keeps the 4:3 game's view up and down and sees more at the sides (`--classic-fov` for the game's own, which crops) |
| **The window** | pcrecomp's presenter: resizable, F11 or Alt+Enter for borderless fullscreen, F10 for settings, its size and place remembered in `kiss.ini` |
| **The pad** | an Xbox pad plays with KISS's default controls (`--no-pad` to turn it off) |
| **No reduced-color relaunch** | the 16-bit surfaces the renderer needs are made 16-bit directly, on a 32-bit desktop |
| **`--classic`** | the original renderer (the RGB device, 640x480), shown in the same window |

How it works, what the renderer calls, and how it was measured:
**[docs/remaster.md](docs/remaster.md)**.

| The original (`--classic`, 640x480) | The remaster (1920x1080, Hor+) |
|---|---|
| ![classic](docs/screenshots/remaster-classic.png) | ![remaster](docs/screenshots/remaster-level1.png) |

| 2560x1080 | The game's own view at 16:9 (`--classic-fov`) |
|---|---|
| ![ultrawide](docs/screenshots/remaster-ultrawide.png) | ![vert-](docs/screenshots/remaster-vert.png) |

## Screenshots

Real output of `build\kiss.exe --headless --run --classic ... --shot`,
recompiled code throughout (`d3d.ren`'s back buffer, 640x480, from v0.1.0):

| | |
|---|---|
| ![Third Law](docs/screenshots/third-law.png) | ![Choose a user profile](docs/screenshots/profile.png) |
| ![New game](docs/screenshots/new-game.png) | ![Difficulty](docs/screenshots/difficulty.png) |
| ![Character select](docs/screenshots/character-select.png) | ![The intro, in the first world](docs/screenshots/intro.png) |


| The first level, at the start | after turning right, a jump and walking forward |
|---|---|
| ![start](docs/screenshots/level1-start.png) | ![moved](docs/screenshots/level1-moved.png) |

## Documentation

- [docs/building.md](docs/building.md): the game folder, building by hand, the options
- [docs/testing.md](docs/testing.md): the dry run, the headless run into the first level, every host flag
- [docs/bringup.md](docs/bringup.md): every wall so far and its fix
- [docs/lithtech.md](docs/lithtech.md): LithTech 1 to LithTech 2, what carried over from Shogo
- [docs/remaster.md](docs/remaster.md): the 3D on the GPU, widescreen, the window and the pad; the renderer's census and the measurements
- [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md)

## Contributors

See **[CONTRIBUTORS.md](CONTRIBUTORS.md)** for who did what.

## License

MIT for this repository's own code ([LICENSE](LICENSE)). KISS Psycho Circus:
The Nightmare Child is © Third Law Interactive and Gathering of Developers,
LithTech © Monolith Productions; none of their files, and nothing generated
from them, is in this repository ([NOTICE.md](NOTICE.md)).

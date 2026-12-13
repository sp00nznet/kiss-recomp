# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## [Unreleased]

### Added
- The remaster ([docs/remaster.md](docs/remaster.md)): `d3d.ren`'s Direct3D 6
  drawn on the GPU through pcrecomp's `gpu3d/d3d6` (Direct3D 11), with its
  second texture stage, so the first level is lightmapped in one pass as on a
  multitexture card of 2000 (needs pcrecomp#240). In the first level on a
  Radeon RX 6700, offscreen: 27-28 frames a second at 1920x1080, 35 at
  640x480, 26 at 2560x1080, 14 at 3840x2160; `--classic` (Direct3D's
  RGB device) 7.7-7.9 at 640x480.
- Any resolution: the engine draws at `--res WxH`, by default 16:9 at 85% of
  the work area (headless: 1920x1080).
- Widescreen (Hor+): `hook_fov` on the engine's SetCameraFOV (client.exe
  `0x01CAE7B0`) gives a wide screen the 4:3 game's vertical view and widens the
  horizontal one; `--classic-fov` for the game's own.
- The window through pcrecomp's presenter (`present_attach`): F10 settings,
  F11 and Alt+Enter fullscreen, its place and size in `kiss.ini`; an Xbox pad
  as KISS's default keys (`--no-pad`).
- `--fps`, `--d3d6-log` (the renderer's census), `--stages`, `--msaa`,
  `--res`, `--classic`, `--classic-fov`; `--shot` and `--record` take gpu3d's
  picture at its full size.
- `--blur S:MS`: the window loses the focus in a test run. With it, why the
  game stood still when the window lost the focus and crashed when it came
  back: the engine frees `d3d.ren` and loads it again, and the host gave the
  second load the first run's data and no `DllMain`. `d3d.ren` now unloads and
  loads fresh, as on Windows.

### Changed
- No relaunch under Windows' `16BITCOLOR` layer by default: d3d6 makes the
  surfaces 16-bit itself (`--classic` still relaunches).
- The Setup shortcut runs `kiss.exe --run`; the host passes the engine its own
  `+windowed 1 +RGBRast 1 +ScreenWidth/+ScreenHeight` (and `+soundenable 0`
  under `PCRECOMP_MUTE`). Setup checks pcrecomp for the second texture stage.

### Fixed
- Over ssh (a test VM's session 0) the menus took no keys: the engine's window
  is never visible there, and `--key` posted only to visible windows. The host
  also finds it by its title now; the scripted path reaches the first level
  headless on the netlab testbox.

## [0.1.0] - 2026-11-20

- Builds against pcrecomp main; the `pcrecomp-ingame` branch is merged.

### Added
- First boot of KISS Psycho Circus 1.13 on pcrecomp `native32`: 8 modules
  (`client.exe`, `server.dll`, `d3d.ren`, `cshell.dll`, `cres.dll`,
  `object.lto`, `sres.dll`, `cdaudio.dll`), 28,494 functions, 0 lift errors,
  no IDA. Started from the Shogo recomp ([docs/lithtech.md](docs/lithtech.md)
  says what carried over).
- Through the menus into a new game: the Third Law logo, the profile screen,
  the main menu, New Game, the difficulty, the character select (3D models)
  and the in-engine intro in the first world, driven by `--key`.
- `--headless` (pcrecomp `native32_headless`): the game on a private desktop
  that is never shown; `--shot` reads `d3d.ren`'s back buffer after its
  present, `--record FILE.mp4` pipes every frame to ffmpeg.
- Diagnostics: `--heap-check`, `--native MODULE`, `--di-probe`, and a crash
  report that names the faulting page's state and the native stack.
- In the first level: moving, turning and jumping, headless. `--key
  VK[:MS]@S` holds a key and feeds native32's synthetic DirectInput keyboard
  under `--headless`; `L<S>` times count from the level load.
- `NOTICE.md`, `CONTRIBUTING.md`, `CONTRIBUTORS.md`, `docs/building.md`,
  `docs/testing.md`.
- `Setup.cmd` (`tools/setup.ps1`), `launcher/launcher.json`, the hand-run
  `installer` workflow, `docs/bringup.md`, `docs/lithtech.md`.

### Fixed
- Setup and the launcher fetched pcrecomp's `pcrecomp-lithtech2` branch, which
  lacks `native32_input_key`, so a fresh clone did not compile. They use
  `pcrecomp-ingame` now, and Setup checks for it.

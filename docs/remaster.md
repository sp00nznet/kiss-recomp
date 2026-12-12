# The remaster: KISS Psycho Circus's 3D on the GPU

`d3d.ren`, the renderer of KISS's LithTech 2, is a Direct3D 6 renderer. On
today's Windows DirectDraw has no hardware 3D, so the only device it could
find was Direct3D's RGB software rasterizer: 640x480 and a few frames a
second. The remaster answers its Direct3D with pcrecomp's `runtime/gpu3d`
(Direct3D 11) through `gpu3d/d3d6.c`, the Direct3D 6 that
[Shogo](https://github.com/sp00nznet/shogo-recomp) (LithTech 1) put there,
and draws at any size.

## Which Direct3D (the census)

DirectX 6, the same interfaces as Shogo's renderer. The GUIDs in `d3d.ren` are
`IDirectDraw4`, `IDirect3D3`, `IDirect3DTexture2` and the RGB, MMX, Ramp and
HAL device IDs; its imports are `DirectDrawCreate` and `DirectDrawEnumerateA`,
nothing of DirectX 7. `--d3d6-log` (pcrecomp's `D3D6_LOG`) prints the devices,
the caps the game asked for and each new combination of draw state once. In
the menus and the first level:

| | |
|---|---|
| Interfaces | `IDirectDraw` then `IDirectDraw4` and `IDirectDrawSurface4`; `IDirect3D3`, `IDirect3DDevice3`, `IDirect3DViewport3`, `IDirect3DTexture2` |
| Device | the RGB device (`+RGBRast 1`, `{A4665C60}`), the only one listed: its caps are what the game decides from |
| Drawing | `DrawPrimitive` and `DrawIndexedPrimitive` only: no vertex buffers, no strided draws, no execute buffers |
| Vertices | `D3DFVF_TLVERTEX` (0x1C4) for most things; `0x2C4` (`D3DFVF_TEX2`, a second coordinate set) for the lit world |
| Texture stages | **two**: stage 0 `MODULATE` (texture, diffuse); stage 1 the lightmap, `MODULATE` or `MODULATE2X` (texture, current) with its own coordinates. "Using 1 pass lightmapping" |
| Blending | off, `SRCALPHA`/`INVSRCALPHA`, `SRCALPHA`/`ONE` (additive) and `ZERO`/`ONE` (depth only) |
| Textures | filled by `Lock`; 16-bit back buffer and 2D |

So, unlike Shogo, KISS needs the second texture stage: on a device that can
blend `ZERO`/`SRCCOLOR` and validates two stages it lightmaps the world in one
pass. pcrecomp's gpu3d gained it (stage 1's ops, arguments, texture and
coordinates), and d3d6 a fix: the game enumerates the devices before it asks
for `IDirect3D3`, so d3d6's `GetCaps` had nothing to answer with and gave empty
caps; the game then saw no blend modes, decided it was "not lightmap capable"
and drew the level with no lighting at all (bright and flat). `GetCaps` now
asks the real Direct3D for the devices itself.

## How it is drawn

`shim_DirectDrawCreate` (`src/runtime/host.c`) calls native32's own and then
`d3d6_attach` on the `IDirectDraw` the game got. d3d6 answers `IDirect3D3`
with its own, wrapping Windows' (the devices, their caps and the RGB device's
texture formats, so the game takes the paths it took in software); its device
hands the triangles to gpu3d; textures stay the game's surfaces and are
uploaded when it locks them; every surface made without a pixel format is
16-bit 5-6-5 (no more relaunch under Windows' `16BITCOLOR`); the 2D blitted
into the back buffer between scenes goes in as a layer where it was drawn; and
the present goes to gpu3d instead of the primary.

The engine draws at `+ScreenWidth`/`+ScreenHeight`, which the host sets to
`--res` or, by default, 16:9 at 85% of the desktop's work area, so the 3D, the
HUD and the text are drawn at that size, not scaled up from 640x480 (the HUD
and the menus are LithTech's own, at their pixel size: small at 4K).
`--classic` keeps the RGB device and 640x480 and shows its picture through
gpu3d; it is the original renderer, and still relaunches under `16BITCOLOR`.

The menus are 2D, a full-screen back buffer converted to 32 bits a frame on
the CPU. That conversion was a loop and a divide per channel, 33 ms a frame at
1920x1080 (26 frames a second in the menus); pcrecomp now converts 16-bit
pixels through a table, 7 ms (85 frames a second).

## Widescreen (Hor+)

The engine's `SetCameraFOV` (client.exe `0x01CAE7B0`, cdecl: camera, fovX,
fovY, kept at camera+0x150/0x154) is Shogo's (`0x00409C50`) moved, and the
shell (CSHELL `0x200D338C`) calls it the same way: fovX 90 degrees, fovY =
fovX x height / width. On a 16:9 screen that keeps 90 degrees across and loses
picture above and below (Vert-). `hook_fov` widens both by the screen's shape
over 4:3 instead: fovY back to the 4:3 game's (67.5 degrees: 1.1781 rad at
1920x1080, where the game asked 0.8836) and fovX's tangent by the same factor
(106 degrees). `--classic-fov` keeps the game's own.

## The window and the pad

At the first frame the engine's window goes to pcrecomp's presenter
(`present_attach`): F10's settings, F11 and Alt+Enter for fullscreen, the
window's place and size in `kiss.ini`, and the Xbox pad. gpu3d draws into the
window at its size. The pad presses the keys of KISS's default controls
(`autoexec.cfg`'s rangebinds, `pad_tick`) while the window is in front: left
stick move and strafe (Up/Down, S/F), D-pad the arrows, right trigger fire
(Ctrl), left trigger walk (Shift), A jump (and Enter in the menus), B duck, X
use, the bumpers the inventory, Y the next weapon (1 to 6), Start Escape, Back
the scoreboard. `--no-pad` turns it off.

The right stick is analog look: `hook_read_input` adds it to what the engine's
ReadInput (client.exe `0x01CD4220`) hands the shell for the mouse, where 1 is
1/8 radian. Its settings are `[pad]` in `kiss.ini`: `turn_x` and `turn_y`
(degrees a second at full deflection, 130), `deadzone` (percent, 18), `curve`
(percent, 200: the deflection squared), `ramp` (ms to full speed, 200) and
`invert_y` (0).

## Input from ssh

On the netlab test VM, run over ssh (session 0), the engine's window is never
visible, and the host found the window to post the menus' `WM_KEYDOWN` to only
among visible ones: the menus took no keys at all (the v0.1.0 build too, there;
it was brought up over RDP). The host now also takes the window titled "The
Nightmare Child", and the scripted path reaches the first level and moves
there, headless, on the GPU and on `--classic`.

## How it was measured

On the netlab GPU testbox (AMD Radeon RX 6700, passed through to a VM), over
ssh in session 0, with `--headless` (a desktop of the run's own) so the picture
is drawn offscreen at `--res` and nothing is presented to a display. The same
scripted path each time (`docs/testing.md`): the logo, the profile, a new game
on Lullaby as Pablo Ramirez, the intro skipped, then the first level standing
at its start. `--fps` prints the frame rate every 5 s with what d3d6 did a
frame; the numbers are its steady lines in the level. The generated C is
compiled at `/Od` (the default build). Muted.

| Run | Engine draws | Frames a second in the first level | d3d6 a frame |
|---|---|---|---|
| `--classic` (the RGB rasterizer) | 640x480 | 7.7-7.9 | |
| GPU | 640x480 | 35 | 3.7 ms |
| GPU (the default), Hor+ | 1920x1080 | 27-28 | 9 ms |
| GPU, `--classic-fov` (Vert-) | 1920x1080 | 31-32 | 8.4 ms |
| GPU | 2560x1080 | 26.4 | 10.5 ms |
| GPU | 3840x2160 | 13.7 | 42 ms |
| GPU, the generated C at `/O2` (`-DGEN_OPT=/O2`) | 1920x1080 | 33-34 | 9 ms |

About 1,300-1,400 draws and 4,700-5,600 triangles a frame. At 640x480 the
GPU is not the limit: d3d6 takes 3.7 ms of a 29 ms frame, and the rest is the
lifted engine and game code at `/Od`. What grows with the size is the
present's CPU conversion of the 16-bit back buffer (the HUD layer) to 32 bits,
even through the table: 42 ms a frame at 3840x2160. Hor+ draws more of the
level than Vert- (more draws), so it is a few frames slower. The `/O2` build
(131 s on the farm, slot `kisso2`; it did not stall as Shogo's did) is a fifth
faster and played the same path, but has had one run, so `/Od` stays the
default. The menus run at 85 frames a second at 1920x1080 (26 before the
conversion table).

In a window in the testbox's desktop session (a scheduled task, real input),
the window, its size, `present_attach` and F11's borderless fullscreen work
(the presenter logs each), at 7-8 frames a second: that VM's display is not
the RX 6700, so every frame is copied across adapters (as Shogo and
MechWarrior 2 measured there). The pad mapping has not met a real pad.

Before the caps fix the level drew 35 frames a second at 1920x1080 and no
lightmaps (`remaster-unlit.png`): the one-pass lightmaps cost about a fifth.

## Screenshots

The start of the first level unless noted (`--shot`: gpu3d's picture at its
full size, scaled down for the repo; `--classic` reads the back buffer,
640x480), in `docs/screenshots/`:

| | |
|---|---|
| `remaster-classic.png` | the RGB device, 640x480, the original |
| `remaster-gpu-640.png` | the GPU, the engine at 640x480: the same frame, lightmaps in one pass |
| `remaster-level1.png` | 1920x1080, Hor+ |
| `remaster-vert.png` | 1920x1080, `--classic-fov`: the game's own view, cut above and below |
| `remaster-ultrawide.png` | 2560x1080, Hor+ |
| `remaster-unlit.png` | 1920x1080 before the caps fix: no lightmaps |
| `remaster-menu.png` | the profile screen at 1920x1080 (LithTech's menu at its pixel size) |
| `remaster-moved.png` | 1920x1080, `/O2`: after turning right, a jump and walking forward (`--key`) |
| `remaster-window.png` | the presenter's window on the testbox desktop (the intro, 1080x608) |

The 3840x2160 shot was not written ("cannot write": gpu3d had no read-back
buffer, 33 MB; the 32-bit host's address space late in a run is the likely
cause), so there is no 4K picture here yet.

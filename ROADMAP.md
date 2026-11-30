# Roadmap

## Done
- All 8 modules lifted (28,494 functions, 0 errors, no IDA) and linked into
  one host on `native32`.
- The menus, a new game and the in-engine intro; moving, turning and jumping
  in the first level, headless.
- Setup.cmd from a fresh clone to the shortcut.
- **The remaster** ([docs/remaster.md](docs/remaster.md)): the renderer's
  Direct3D 6 on the GPU (pcrecomp `gpu3d/d3d6` with a second texture stage,
  pcrecomp#240), any resolution, Hor+, the presenter's window and the pad;
  `--classic` keeps the RGB device.

![The first level at 1920x1080 on the GPU](docs/screenshots/remaster-level1.png)

## Next
- **Play the first level** for real: fire (mouse button 0 / Ctrl), mouse look
  (native32's synthetic mouse), through Madam Raven's tent into the first world.
  By hand in the window with the pad: the pad mapping (`pad_tick`) has not met
  a real pad yet.
- **Remaster follow-ups**: the HUD and the menus are LithTech's at their pixel
  size (small at 4K: scale the 2D layer, or the engine's own menu scale); the
  lightmapped world is a little darker than the RGB device's two-pass picture
  (it is the game's own one-pass `MODULATE`/`MODULATE2X` choice; check against
  a card of the day); the frame is now the lifted code's at `/Od`, so the `/O2`
  build of the generated C; a window on a real GPU desktop (the testbox's
  desktop is WARP, so the window there was only checked for F10/F11 and size).
- **Sound**: runs are muted (`+soundenable 0`); turn Miles on and check it,
  and the Interactive Music (`ima.dll`) score.
- **A conformance harness** (REPO_RULES section 9): fixed milestones (the
  dry-run bind counts, the profile screen, the main menu, the character
  select, the intro), each checked by a back-buffer shot, with a pass count
  in the README and a `QA` line in the netlab recipe.
- **Finish a farm build**: `netlab build kiss-recomp` (generated C at /Od);
  the testbox VM was unreachable when the recipe went in.
- Key timing: menu presses are at fixed seconds and drift when a run is
  slower (`--record`); in-level ones can count from the level load (`L<S>`).

## Later
- Multiplayer and `Dedicated.exe` (not lifted).
- The launcher, `psycho.exe` (MFC; it only writes the command line).
- A game-file helper that builds the 1.13 folder from the CD and the two
  patches.

## Out of scope
- Shipping any game file, the patches, or the generated C.

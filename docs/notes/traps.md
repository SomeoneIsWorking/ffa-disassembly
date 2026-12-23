# Facts that cost us a wrong turn

Ours, from the port's work. "DX" is the published colour hack of this ROM (IPS SHA-1 `ac7226022c61756468aaac6cf0921ede7a158f99`), which adds
banks and code of its own.

- **Actor baseline and OAM bias.** OAM's visible pixels begin at raw `(x - 8, y - 16)`, but entity
  WRAM `x`,`y` match the metasprite's raw OAM anchor: `x` is its horizontal centre and `y` is its
  16px baseline/foot. Do **not** subtract the hardware bias when mapping an entity into world space.
- **Room addressing is one byte everywhere:** `sceneId = (roomX << 4) | roomY`, used by the DX colour
  chain and independently by `scriptOpCodeLoadRoom` (bank00:`$11b7`). A room reading `(0,0)` mid-load
  is the `$2b59` zeroing window, not a decoding error.
- **The DX colour chain has two selector tables and both have sentinels.** Bank `$11` holds two
  identical-shape 16x256 tables — the ATTRIBUTE page at bias `$41` and the PALETTE block at bias
  `$61`. They agree on only 228 of 1100 rooms, so one number standing in for both mis-colours 872.
  Entry **0 means block `$1f`** and **`$7f` is computed at run time** from live `[$d7d4]`, which the
  ROM alone cannot supply (6 rooms). Bank `$11` holds the attribute page; the palette block is its
  own table.
- **A clean script load leaves the STATUS WINDOW on screen** (72 cells on map `$00` (5,5)), so a
  pixel comparison must exclude rows at/below WY when the window is enabled.
- **The DX patch edits metatile tables (bank 08) and relocates room data into banks the base ROM
  does not have** (map `$07` lives at bank `$18` there). "Use the base ROM" is right for collision
  analysis and wrong for comparing anything a DX run produced.
- **`ldh A,[C]` hides an I/O read from grep.** Enumerating rLY reads by symbol finds five sites and
  misses `$1e0e`, which reaches `$ff44` through C, plus six rSTAT polling loops.

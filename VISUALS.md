# VISUALS

Visual inventory of the DDT_Box / Haboob look screens. This maps visual layers, overlays, page routing, constants, colors, geometry, and timing already read from `firmware/src/app/ui.c` and related files. Pending sections are listed and will be appended one function at a time.

Primary sources:

- `firmware/src/app/ui.c`
- `firmware/src/app/app.h`
- `firmware/src/app/main_fm1.c`
- `firmware/src/app/setwire.c`
- `firmware/src/app/plat.h`

## Update and overlay model

`main_fm1.c` calls `ui_frame()` at most every `16 ms`. `draw_main()` normally skips every third `ui.frame`, giving about 20 main visual updates per second.

`ui_frame()` visual precedence:

1. `draw_ask()` owns the whole screen during a setwire question.
2. `draw_out()` owns the whole screen for a set outcome, `OUT_SHOW = 3000u`.
3. `grid_up()` shows the effects grid when `ui.fx` is set or REC is held long enough (`GRID_HOLD`), then `draw_main()` still runs for announcer/signature purposes.
4. Otherwise the normal visual path is `draw_header()`, `draw_main()`, `draw_knobs()`.

Overlay state helpers: `ask_watch()`, `out_end(0)` when `ui.out_until` expires, `sxw_tick(plat_ms())`, `tape_clock(plat_ms())`, `ann_tick(plat_ms())`, `groove_tick()`, `cue_tick()`.

## Splash

`ui_splash(int f)` draws two `240 x 120` bands with `splash_band(f, 0)` and `splash_band(f, 120)`.

`UI_SPLASH_N = 26`, about `1.4 s` at `55 ms` frames.

`main_fm1.c` advances splash with `fm1_delay_ms(55)`.

`Splash_band()`:

- Fonts: `F[5] = {&FONT_L, &FONT_L, &FONT_M, &FONT_B, &FONT_S}`.
- Font heights: `FH[5] = {32, 32, 24, 16, 16}`.
- Name row center: `YC = 70`.
- Ring colors: `C[5] = {K_TEXT, K_PAD, K_BELL, K_BASS, K_PULSE}`.
- Ring center: `x = 120`, `y = YC - oy`.
- Ring birth frames: `born = 1 + k * 4`.
- Ring radius: `r = 12 + age * 8`.
- Ring alpha: `1.0f - r / 140.0f`.
- Main title appears from `f >= 1`, centered horizontally.
- `DESERTWOLF` appears from `f >= 20`, centered at `y = 204 - oy`, `FONT_S`, `K_ACC` faded in.
- Version line appears from `f >= 22`, centered at `y = 224 - oy`, `FONT_XS`, `K_DIM`.

## Ask and OUT overlays

Known constants:

- `SXW_ASK_MS = 30000u` in `setwire.c`.
- `ASK_SIG = 0x41534B21u`.
- `OUT_SIG = 0x4F555421u`.
- `OUT_SHOW = 3000u`.
- `OUT_GRACE = 400u`.

`draw_ask()` and `draw_out()` are whole-screen paths before normal header/main/knobs.

Known ask/out band helpers:

- Ask and out bands use two `240 x 120` bands.
- `ask_bar()` draws a rounded `10 px` bar, track `K_LINE`, filled portion in a supplied color.
- Ask titles normally use `K_ACC`; delete questions use `K_FROST`.
- Known ask highlight panel: `cv_round(55, 132 - oy, 130, 42, 6, K_ACC)`.
- Known out time bar: `x = 40`, `y = 214 - oy`, `w = 160`.

Pending: exact full `draw_ask()` and `draw_out()` layout details beyond these fragments.

## Card overlay

`draw_card()` draws a temporary card near the middle/main area.

Known card geometry:

- `w = 196`
- `h = 50`
- `x = CX - w / 2`
- `y = 34`
- `CX = 120`

Known card state fields: `ui.card_until`, `ui.card_t0`, `ui.card_col`, `ui.card_head`, `ui.card_text`, `CARD_FADE`.

Known behavior: rounded panel/edge, brighter while fresh (about `120 ms`), fades over `CARD_FADE`. Head uses `FONT_B` at `y + 4`; body uses `FONT_XS` at `y + 28`, color `K_TEXT`. Pending: exact `CARD_FADE` value.

## Main page routing and signatures

`draw_main()` skips unless `ui.frame % 3u` is zero.

`grid_up()`:

```c
return ui.fx || ((ui.btn >> B_REC & 1u) && plat_ms() - ui.down_t[B_REC] >= GRID_HOLD);
```

When `grid_up()` is true, `draw_main()` handles the effects-grid path and returns before normal Chords/Pattern pages.

Known grid behavior:

- `draw_grid()` uses hash signature `0x47524944u`.
- It clears header/knob signatures.
- It calls `grid_band(0)` and `grid_band(120)`.

Known Pattern routing:

- Pattern uses `V_PAT`.
- After pattern drawing, known pattern path calls `draw_oct(now)`, `draw_big(now)`, then `cv_blit(0, MAIN_Y)`.

Known signature state:

- `draw_where()` is currently empty, but `where_sig` tracks header/picture state.
- `where_sig` inputs include `en_song_ph`, `en_bars`, `en_drift`, `en_section`, `en_phrase_bar`, `en_playing`, `ui.solo`, `ui.lock`, `en_frozen`, `ui.view`.
- Set/list signatures use `setlist_sig()` and known marker `0x53455420u`.
- `big_on(now)` affects set-list signatures when the big ring changes state.

Pending: full exact `draw_main()` view routing table.

## Header and battery

Known battery helpers:

- `batt_bars()` thresholds: `>= 591` gives 3, `>= 561` gives 2, `>= 531` gives 1, else 0.
- `batt_pct()` maps raw battery `521..601` to `0..100`.
- USB power display: `1 + (plat_ms() / 600u) % 3u`.

Known header concepts:

- Header has title/value area.
- Battery bars on the right.
- USB charging animates roughly every `600 ms`.
- Master clipping shows a red dot.
- Known clip badge: `cv_disc(235, 13, 1, RGB(230, 64, 56))`.

Pending: exact full `draw_header()` layout, exact battery bar geometry, exact text positions.

## Knobs and arc rings

`draw_knobs()` draws in the normal path after header/main.

`arc_th()`:

- Start turn: `a0 = 0.375f`.
- Sweep: `sweep = 0.75f`.
- Default `arc()` thickness: `3.4f`.
- `bipolar & 1` enables bipolar fill.
- `bipolar & 2` means no separate handle dot.
- Handles are discs drawn near middle radius `rm = ro - th * 0.5f`.

`arc_span_w()`:

- Draws an LFO span over/under a knob ring.
- Default `th = 3.4f`.
- Outer span radii: `ro = r + (bold ? 3.7f : 2.7f)`, `ri = r + 1.0f`.
- Inner span radii: `io = r - th - 0.6f`, `ii = io - (bold ? 2.8f : 1.5f)`.
- Current dot is drawn at angle `(a0 + sweep * fn) * FM_TWO_PI` and radius `rm`.

`arc_mark()`:

- Small radial tick past a knob ring at a zone threshold.
- On thick rings, mark can be two pixels wide.

Known zones:

- Motion: `0 Breathes`, `40 Sections`, `70 Breaks`.
- Hits: `0 Shaker`, `15 Open hat`, `40 Offbeats`, `70 Rim`.
- Bass Density: `0 Sparse`, `30 Pickups`.

Pending: exact `draw_knobs()` page layout and exact knob positions.

## Big ring and oct ring

Known constants:

- `BIG_R = 40`
- `BIG_CY = 64`
- `OCT_FADE = 250u`

Known oct behavior:

- Erases behind ring with a disc around `r + 7`.
- Draws ring/value arc using `arc_th()`.
- Draws panel under the ring.
- Shows level number in ring center, or `MUTED` when muted.
- Oct color order: `{K_PAD, K_BELL, K_BASS, K_PULSE, K_NOISE, K_PULSE, K_TEXT}`.
- Oct value smooths with `ui.oct_v += (v - ui.oct_v) * 0.55f`.

Known big-ring behavior:

- Big value smooths with `ui.big_v += (tf - ui.big_v) * 0.55f`.
- Helpers: `big_title`, `big_panel`, `zone_label_at`.
- Zone labels appear around the big ring.

Pending: exact full `draw_oct()` and `draw_big()` bodies.

## Ripples infrastructure

Known constants:

- `CX = 120`
- `CY = 48`
- `RIP_N = 10`
- `RIP_R = 124`
- `RIP_V = 0.068f`
- `PIC_Y1 = 90`
- `RIP_K = 8`
- `RIP_W = 64`
- `EPK_N = 16`
- `HABOOB_DUST = 1` (compile-time; 0: the `wave_ring()` rings as they were, to compare)
- `DUST_MAX = 220` (grains a frame, all ripples and repeats together)
- dust squash `0.44f`, drift `15..25 px` right and `3..5 px` down (the specks')

`circle()` is a midpoint one-pixel outline.

Echo repeat helper uses `en_echo_ms`, `en_echo_pk`, `EPK_N`, thresholds `0.004f` and `0.05f`, `RIP_K`, `RIP_W`.

Ripple layers include chord, pings, bass, drums.

`draw_ripples(uint32_t now)`:

- Layer colors: `LC[4] = {K_PAD, K_BELL, K_BASS, K_PULSE}`.
- Repeat spacing: `ms = en_echo_ms > 20.0f ? en_echo_ms : 400.0f`.
- Draws all `RIP_N` ripples, returning `1` if any ripple still lives.
- Each active ripple uses state fields: `on`, `t0`, `w[RIP_W]`, `nk`, `a[k]`, `lay`, `thr`, `done`.
- Ripple weights are normalized from byte range: `rip[i].w[j] * (1.0f / 127.0f)`.
- For each echo repeat `k`:
  - `age = now - rip[i].t0`
  - repeat time `t = age - k * ms`
  - radius `r = 5.0f + t * RIP_V`
  - alpha `rip[i].a[k] * (1.0f - r / RIP_R)`
- Before each repeat, the 64-step ripple shape is smoothed once per passed repeat:
  `tmp[j] = 0.25f * (w[(j + RIP_W - 1) % RIP_W] + 2.0f * w[j] + w[(j + 1) % RIP_W])`.
- Skips repeats before birth (`t < 0`), expired radius (`r >= RIP_R`), or too faint (`a < 0.05f`).
- Color choice:
  - frozen chord/early layer: `K_FROST`
  - thrown stab: `K_ACC`
  - otherwise layer color `LC[rip[i].lay & 3]`
  - color mixed from `K_BG` with alpha `q16(a * 2.0f)`
- (Haboob, `HABOOB_DUST` 1 by default) each visible repeat is drawn as a puff of sand grains by `dust_puff()`
  instead of rings: `14 - 2*k` grains, never under four (a throw: half again, `1.5x`), at the repeat's radius `r`
  with the specks' `0.44f` vertical squash, `2x2` px (`3x3` for a thrown stab's `k = 0`), in the color just chosen
  (a thrown `k = 0` brighter: `q16(a * 2.0f + 0.35f)` toward `K_ACC`).
  - Each grain's own place comes from `dust_hash()` of the ripple index, its `t0 & 1023`, `k` and the grain index -
    never `frand()`, so nothing flickers frame to frame.
  - The shape still dissolves: the weight `w[g * RIP_W / n]` sets whether that grain is kept
    (kept while `q <= 0.30f + 0.70f * |w|`) and how far out it sits (`r + d * w * (1 + 0.35f * k)`), the shape
    amplitude `d` still `4.0f * rip[i].a[k]`.
  - Radial scatter `(3.0f + 2.2f * k) * (a throw: 1.6x)` - later echoes looser and dustier.
  - Grains are blown right `15..25 px` and down `3..5 px` with the repeat's own age (`u = t / 900 ms`, capped at 1),
    the specks' drift, so the puffs blow downwind.
  - Grains are only `cv_rect`, `DUST_MAX = 220` of them a frame (a shared budget across ripples and repeats).
- (`HABOOB_DUST 0`) two `wave_ring()` rings at `r` and `r + 1.0f` (a throw: a third at `r + 2.0f`), each with
  amplitude argument `4.0f * rip[i].a[k]`.
- If a ripple is done, has no visible repeats, and is older than `200 ms`, it turns off.
- `rip_src` chooses whether ripples come from the whole song or a specific layer: `-1` whole, `-2` unset/other, otherwise a layer.

Pending: exact `wave_ring()` geometry helper called by `draw_ripples()` (`HABOOB_DUST 0`).

## Specks

Specks are transient sand grains drifting across the ripple picture area.

Known behavior:

- Elliptical placement around `CX`, `CY` (the taking unchanged, `specks_take`).
- Radial spread roughly `12` to `96`.
- Vertical compression about `0.44f`.
- Life lengths by `spk.k`: `700u`, `500u`, `350u` for `k = 2, 1, 0`.
- Drawn radius: `3` for `k = 2` and `1`, `2` minimum (a `5x3` blob, so a grain still reads on the small screen).
- Drift with age (`draw_specks`): right about `15..25 px` and down about `3..5 px` over the grain's own life; the per-grain
  spread comes from a hash of its `x`, `y` and `t0`, so they do not move in lockstep.
- Alpha fades with age.
- Colors: `K_BG` mixed toward a per-grain mix of `K_ACC` (gold) and `K_TEXT` (sand); the bigger the grain, the nearer `K_TEXT`.

## Orbits / ping loops

Known orbit behavior:

- Draws ping loops as rings around ripple center.
- Loop radius: `rr = 30.0f + 13.0f * i`.
- Angle uses `en_loop_pos[i]` and `EN_LOOP_LEN[i]`.
- Glow uses `en_loop_glow[i]`.
- Placement is a flattened ellipse style, with horizontal spread larger than vertical.
- Angle base starts near the top of the loop.

Pending: exact full `draw_orbits()` body.

## Scope picture

Known behavior:

- Older scope buffer and current buffer drawn oldest-first.
- Zero-crossing search in trace window.
- Maximum amplitude over trace window.
- Automatic gain scales waveform into the picture.
- Older phosphor traces are faded before the current trace.
- Dotted middle graticule and edge ticks.

Known constants: `SC_X`, `SC_Y`, `SC_W`, `SC_H`, `SC_STEP`.

Pending: exact `SC_*` values and exact scope geometry.

## Spectrum picture

Known behavior:

- 512-point FFT pipeline with Hann window.
- Band edges: `{1, 2, 3, 4, 5, 6, 7, 9, 12, 16, 22, 30, 40, 55, 75, 102, 138, 188, 256}`.
- dB level formula maps to segments.
- Attack fast, release/decay slow.
- Peaks held/capped and decay.
- Segment colors vary by level and color build.
- `EN_METER_CLASSIC` affects meter colors: `1` classic green/yellow/red; `0` layer colors with top two amber/red.

Known constants: `SP_NB`, `SP_X`, `SP_PITCH`, `SP_SEG`.

Pending: exact `SP_*` values and exact spectrum geometry.

## Tape helpers

Known tape state:

- `tp_shown` stores tape TIME in seconds.
- `tape_clock(plat_ms())` tracks playback since PLAY/Set start.

Known tape concept:

- Tape screen has two reels.
- Tape screen has erase/record/play heads.
- Record head is lit by output.
- Play head is lit by returning echo.
- Tape clock/tempo display and song winding are part of the tape visual.

`draw_tape(uint32_t now)`:

- Reel centers: `lx = 42`, `rx = 198`, `cy = 48`.
- Animation step is clamped: `dt = now - t_last`, max `100 ms`.
- `bars = en_bars * 1/16`.
- Song progress `q`:
  - if in a song section with `en_song_be`, `q = min(bars / en_song_be, 1.0f)`
  - otherwise cycles with `((uint32_t)bars % 256u) * 1/128`
- Tape travel `p` is triangular: `p = q <= 1.0f ? q : 2.0f - q`.
- Reel radii:
  - left reel: `rl = 9 + (int)(19.0f * (1.0f - p) + 0.5f)`
  - right reel: `rr = 9 + (int)(19.0f * p + 0.5f)`
  - so radii vary between about `9` and `28`
- Tape motion speed:
  - `v = en_playing && !en_frozen ? 0.03f * proj.par[P_TEMPO] * (1/122.0f) : 0.0f`
- Tape hue:
  - intro/main/outro use `SONG_HUE[part]` mixed from `K_BG`, main at strength `7`, intro/outro at `9`
  - outside a song uses brown tape: `mix(K_BG, RGB(132, 92, 60), 9)`
- Record head level color:
  - `lvl = mix(K_LINE, K_ACC, q16((mt.db[EN_MT_MASTER] + 36.0f) * (1/36.0f)))`
- Play head returning-echo color:
  - `ec = mix(K_LINE, K_PAD, q16(min(epk previous peak * 4.0f, 1.0f)))`
- Reel angles `al`, `ar` accumulate with `v * dt / radius`, so the smaller reel spins faster.
- Tape path:
  - left side: `line(lx, cy + rl, 84, 86, tape)` and adjacent `line(lx + 1, cy + rl, 85, 86, tape)`
  - deck run: `cv_rect(84, 86, 73, 2, tape)`
  - right side: `line(rx, cy + rr, 156, 86, tape)` and adjacent `line(rx - 1, cy + rr, 155, 86, tape)`
- `tp_reel()` exact geometry:
  - draws wound tape as a filled disc, row at a time, using half-width `sqrt(r*r - dy*dy)`
  - draws tape layers as circles from `r - 4` down to `> 8`, step `-5`, color `mix(K_BG, tape, 11)`
  - flange: `circle(cx, cy, 30, K_LINE)`
  - three spokes at angles `ang + j * 2.0943951f`, from radius `7` to `29`, color `K_LINE`
  - spokes turn anticlockwise because `s = -fm_sinf(a)`
  - hub: `cv_disc(cx, cy, 6, K_PANEL)`, then `cv_disc(cx, cy, 2, K_DIM)`
- Heads:
  - erase head unlit: `cv_rect(96, 88, 10, 5, K_DIM)`
  - record head lit by master level: `cv_rect(115, 88, 10, 5, lvl)`
  - play head lit by returning echo: `cv_rect(134, 88, 10, 5, ec)`
- Counter layout constants:
  - left x: `TX_L = 95`
  - right x: `TX_R = 144`
  - label row: `TY_LBL = 20`
  - value row: `TY_VAL = 39`
  - sub row: `TY_SUB = 65`
- Left counter:
  - label is `INTRO`, `MAIN`, `OUTRO`, `END`, or `ENDLESS`, using `FONT_XS`, color `K_DIM`
  - for a song section, value is bars left to that section's end:
    - intro end: `en_song_b0`
    - main end: `en_song_bo`
    - outro end: `en_song_be`
  - bars value: `(end > en_bars / 16u ? end - en_bars / 16u : 0u)`, `FONT_M`, color `K_TEXT` when playing else `K_DIM`
  - sub label: `BAR` for one bar, else `BARS`
- Right counter:
  - label: `TIME`, `FONT_XS`, `K_DIM`
  - value: minutes and seconds from `tp_shown`, `FONT_M`, color `K_TEXT` when playing else `K_DIM`
  - song total subline when in a song and tempo exists:
    - `tot = en_song_be * 240 / proj.par[P_TEMPO]`
    - shown as `OF M:SS`, `FONT_XS`, `K_DIM`

## Song lane

Known song lane helper:

```c
w = 232 - LN_X0;
k = w / max(en_song_be, 1);
SGX(b) = LN_X0 + (int32_t)(b * k + 0.5f);
```

Known behavior:

- Intro, main song, and ending are shown in proportion.
- Intro/ending use accent color concept (`K_ACC`).
- Middle/main song uses `K_LINE`.
- Each part/row is drawn from bar where it comes in to bar where it leaves.
- Rows brighten once in and fade out when leaving.
- While live, a white playhead line marks current position.
- Endless can show the same structure dimmed as the song it would be.

`draw_song_lane()`:

- Used when `ui.view == V_SONG`; `draw_lanes()` first calls `draw_lmeters()`, then this returns immediately for Song page.
- Part map: `PART[LN_ROWS] = {0, 1, 2, 3, 4, 4, 5}`.
- `kind = proj.par[P_SKIND] != 0`, `on = proj.par[P_SMODE] != 0`.
- `live = en_song_ph != EN_SG_OFF && en_song_be > 0u`.
- If live, song lengths come from engine fields:
  - `b0 = en_song_b0`
  - `bo = en_song_bo`
  - `be = en_song_be`
- If not live, lengths are predicted from parameters:
  - `b0 = 8.0f * proj.par[P_SINTRO]`
  - `bo = b0 + 8.0f * proj.par[P_SMAIN]`
  - `be = bo + 8.0f * proj.par[P_SOUTRO]`
- Song width: `w = 232 - LN_X0`.
- Bar-to-pixel scale: `k = w / max(be, 1.0f)`.
- Bar-to-pixel macro: `SGX(b) = LN_X0 + (int32_t)(b * k + 0.5f)`.
- Section overview band is drawn at `y = LN_Y0 - 7`, height `3`:
  - intro band: `SGX(0)` to `SGX(b0)`, color `mix(K_BG, K_ACC, on ? 10 : 5)`
  - main band: `SGX(b0)` to `SGX(bo)`, color `mix(K_BG, K_LINE, on ? 14 : 8)`
  - outro band: `SGX(bo)` to `SGX(be)`, color `mix(K_BG, K_ACC, on ? 10 : 5)`
- Each part row:
  - `r` runs `0..LN_ROWS-1`
  - `pt = PART[r]`
  - row y: `LN_Y0 + r * LN_ROW`
  - part comes in at: `in = en_song_in(kind, pt) * b0`
  - part leaves at: `out = bo + en_song_out(pt) * (be - bo)`
  - row color: `ln_col(r)`
  - fade-in x: `x1 = SGX(in)`
  - main x: `x2 = SGX(min(in + 3.0f, bo))`
  - fade-out x: `x3 = SGX(out)`
  - tail x: `x4 = SGX(min(out + 0.2f * (be - bo), be))`
- Row rectangles:
  - fading in: `cv_rect(x1, y + 1, x2 - x1, LN_H - 2, mix(K_BG, c, on ? 7 : 4))`
  - fully in: `cv_rect(x2, y, x3 - x2, LN_H, mix(K_BG, c, on ? 13 : 6))`
  - leaving: `cv_rect(x3, y + 1, x4 - x3, LN_H - 2, mix(K_BG, c, on ? 7 : 4))`
- While live, the current song position is a one-pixel vertical playhead:
  - `at = min(en_bars / 16.0f, be)`
  - `cv_rect(SGX(at), LN_Y0 - 9, 1, LN_ROWS * LN_ROW + 9, en_song_ph == EN_SG_END ? K_DIM : K_TEXT)`

Pending: exact `ln_col()` colors used by `draw_song_lane()`.

## Normal lane area

Known constants:

- `LN_ROWS = 7`
- `LN_Y0 = 94`
- `LN_ROW = 7`
- `LN_H = 5`
- `LN_X0 = 40`
- `VX = 50`
- `LM_X = 8`
- `LM_W = 22`
- `LM_H = 4`

Known lane helper:

```c
LN_XI(i) = LN_X0 + (int32_t)(i * 186 / 15)
```

Known desk meter constants:

- `MT_SEG = 24`
- `MT_DB = 2.0f`
- `MT_X0 = 40`
- `MT_P = 8`
- `MT_W = 6`
- `MT_Y0 = 32`
- `MT_ROW = 14`
- `MT_H = 10`

Known desk meter labels: `CHD PNG BAS KCK HAT NOI MST`.

Known desk meter behavior:

- One row per part: chord, pings, bass, kick, hats, noise, master.
- LED segments left to right: `-48 dB` to `0 dB`, `2 dB` per segment.
- Peak held about a second, then falls.
- Muted parts dark; soloed-out parts dimmed.
- Master duck eats segments from the right.
- Red header clip dot replaces older level-strip behavior.

Pending: exact desk meter row color arrays and exact duck meter geometry.

## Bass lane page

Known constants/concepts: `BASS_ROOT_Y`.

Known playhead panel:

```c
cv_round(VX - 2 + pos * 11, 98, 10, 46, 2, K_PANEL)
```

Known beat grid: `x = VX + i * 11 + 2`, `y = 140`, width `2`, height `4` on quarter beats (`i & 3 == 0`) and `2` on other steps; colors `K_DIM` on quarter beats, `K_LINE` elsewhere.

Known note bar drawing:

- x: `VX + i * 11`
- y: `BASS_ROOT_Y - en_bass_off[i] * 1.3f - 5`
- height: `10`
- width: `bass_len(bar, i, gate) * 11 - 3`
- active note color: `K_BASS`
- nonactive played note color: `mix(K_BASS_T, K_BASS, 9)`
- ghost groove notes draw a faint outline using `mix(K_BG, K_BASS_T, 14)`

Known groove source: `en_groove(en_groove_pat(proj.par[P_GROOVE]))`.

Known A/B concept: `phrase_ab(b, K_BASS)` when `en_phrase_bar == 3 || en_phrase_bar == 7`.

## Chord lane page

Known playhead panel: `cv_round(VX - 2 + pos * 11, 98, 10, 46, 2, K_PANEL)`.

Known beat grid: same as bass lane.

Known step spacing: `x = VX + i * 11`.

Known echo ghost rows:

- y: `116` and `122`
- small outline rectangle: `x + 1`, `x + 6`, vertical `117..121`
- color: `mix(K_BG, thrown ? K_TEXT : K_PAD, 6 + q16(ghost[i]) * 9 / 16)`

Known stab bars:

- velocity fallback: `0.7f`
- height: `8 + 20 * v`
- tail length: based on `en_stab_t60 * 0.5f / step_s`, clamped to next stab distance
- tail rectangles: `x + k * 11 - 4`, y `118`, height `3`, color fading from `K_PAD_T`
- normal stab: `cv_round(x, 120 - h / 2, 7, h, 2, color)`
- normal colors: current playing `K_TEXT`, velocityed `K_PAD`, ghost `mix(K_PAD_T, K_PAD, 8)`
- thrown stab: fixed height `30`, white outer frame `cv_round(x - 3, 120 - h / 2 - 3, 13, h + 6, 4, K_TEXT)`, inner mask `cv_round(x - 1, 120 - h / 2 - 1, 9, h + 2, 3, K_BG)`, fill color current `K_TEXT` or `K_PAD`

Known echo ghost generation:

- only if `!en_ext && proj.par[P_TEMPO] > 0`
- echo offset: `e = en_echo_ms * proj.par[P_TEMPO] / 15000.0f`
- repeats `k = 1..8`
- amplitude starts `en_echo_in`, thrown steps boosted by `1.6f`
- each repeat multiplies by `en_echo_g`
- break if amplitude below `0.05f`

## Pings lane page

Known behavior:

- Four loop rows, lengths conceptually `13, 17, 23, 29` eighths.
- Row y: `100 + l * 11`.
- Loop label mark: `cv_round(VX - 13, y + 3, 5, 4, 1, mix(K_BELL_T, K_BELL, 6 + 2 * l))`.
- Step spacing: `x0 = VX + j * 176 / len`, `x1 = VX + (j + 1) * 176 / len - 2`, center `xc = (x0 + x1) / 2`.
- Current step panel: `cv_round(xc - 4, y - 1, 9, 11, 2, K_PANEL)`.
- Note dot: `cv_disc(xc, ny + 2, 2, color)` where `ny = y + 4 - clamp(n, 0, 4)`.
- Empty step: `cv_rect(xc, y + 4, 1, 1, K_LINE)`.
- Current glow color: `mix(K_BELL, K_TEXT, 4 + q16(g) * 12 / 16)`.
- Non-current note color: `mix(K_BELL_T, K_BELL, 13)`.

## Drums lane page

Known behavior:

- Playhead panel: `cv_round(VX - 2 + pos * 11, 101, 10, 40, 2, K_PANEL)`.
- Step spacing: `x = VX + i * 11`.
- A/B phrase concept: `phrase_ab(b, K_PULSE)` when `en_phrase_bar == 3 || en_phrase_bar == 7`.

Kick row:

- filled kick: `cv_round(x, 106, 8, 12, 2, color)`
- color: current `K_TEXT`; low velocity `mix(K_PULSE_T, K_PULSE, 7)`; normal `K_PULSE`
- ghost tick: `cv_rect(x + 3, 111, 2, 2, quarter ? K_DIM : K_LINE)`

Hats row:

- shaker filled: `cv_round(x, 124, 8, 12, 2, color)`
- open hat outline at same footprint: horizontal edges at `124` and `135`, vertical sides at `125..134`
- hat/open color: current `K_TEXT`; otherwise `mix(K_LINE, K_TEXT, 12)`
- ghost tick: `cv_rect(x + 3, 129, 2, 2, quarter ? K_DIM : K_LINE)`

## Noise lane page

Known behavior:

- Two bars/rows of sixteen steps: bar 1 y about `106`, bar 2 y about `126`.
- Labels `1` and `2` at left.
- Step spacing: `x = VX + i * 11`.
- Active step panel: `cv_round(VX - 2 + (st & 15) * 11, (bar2 ? 126 : 106) - 5, 10, 20, 2, K_PANEL)`.
- Step height: `4 + en_nz_vel[s] * 10 / 255`.
- Colors conceptually `K_NOISE` for hits, `K_LINE`/`K_DIM` for marks/tails.
- Rings/tails fade with `en_nz_t60`.
- Dry random clicks are not shown.
- Muted/no-crackle states blank the lane.

## Pattern page

Known behavior:

- Uses pattern page in main area, often with `draw_oct()` and `draw_big()` overlay rings on Pattern route.
- Pattern colors: `{K_PULSE, K_TEXT, K_DIM, K_RIM, K_CLAP, K_PAD}`.
- Lane labels: `KICK`, `SHKR`, `OPEN`, `RIM`, `CLAP`, `STAB`.
- Step x positions: `x = 38 + i * 12`.
- Lane y positions: `y = PAT_Y0 + l * PAT_ROW` = `17 + l * 15`.
- Selected lane panel: `cv_round(2, y - 1, 236, PAT_LIT, 4, mix(K_BG, K_PANEL, 10))` = `cv_round(2, y - 1, 236, 15, 4, mix(K_BG, K_PANEL, 10))`.
- Playing column: `cv_round(37 + pos * 12, PAT_Y0 - 1, 11, PAT_ROW * (EN_NPLANE - 1) + PAT_LIT, 2, K_PANEL)` = `cv_round(37 + pos * 12, 16, 11, 90, 2, K_PANEL)`.
- Hint under the six lanes: `text_c(120, PAT_HINT, &FONT_XS, "WHITE: STEPS   BLACK + WHITE: ACCENT", K_DIM)` at `y = 118`.
- Accented steps are taller/higher.
- Low-probability steps can be drawn as ring outlines rather than filled blocks.
- Title is drawn in the shifted main header area (`MAIN_SHIFT`).

## LFO pages

Known `draw_lfo(int k)`:

- `k = 0` chord LFO, `k = 1` noise LFO.
- Main picture: `x` from `4` to `236`, center `x = 120`, center y `44`, radius `36`.
- Middle line: `cv_rect(4, 44, 232, 1, mix(K_BG, K_LINE, 10))`.
- Reach ticks along upper/lower reach bounds if `reach > 0`.
- Current vertical line at `x = 120`, from `yc - rr` to `yc + rr`, step `3`, color `K_LINE`.
- Bar ticks under picture at `y = yc + rr + 4`, taller bars for wave cycles or phrase bars.
- Forecast wave ahead drawn dim from center to right.
- Past history drawn from left edge to center, oldest left, fainter with age.
- Wander part drawn as thin pink line using `mix(K_BG, K_RIM, 14)`.
- Wave part drawn as thin white line using `mix(K_BG, K_TEXT, 14)`.
- Current dot: `cv_disc(120, yc - en_lfo_tr[k][(wn - 1u) % EN_LFO_N] * rr / 127, 4, en_playing ? K_TEXT : col)`.
- Reach labels shown at left edge with `FONT_XS` and dark shades.
- `mx = 2.2f` for chord LFO, `mx = 2.0f` for noise LFO.
- Colors: `col = k ? K_NOISE : K_PAD`.

## Chord filter page

Known constants:

- `CF_X0 = 8`
- `CF_X1 = 232`
- `CF_YT = 8`
- `CF_YB = 74`
- `CF_OCT = 11.966f`

Known behavior:

- Draws 10 ms / 100 ms / 1 s decade guide lines as dotted verticals.
- Guide colors use `K_BG` and `K_LINE`.
- Faint stab level curve uses `K_BG` and `K_PAD`.
- Bold cutoff curve uses `K_PAD`.
- Hz labels at ends.
- Uses `en_chord_env()` and `en_chord_cut()`.

## Walk / key-change overlay

Known constants:

- `WK_X = 166`
- `WK_Y = 82`
- `WK_R = 42`

Known behavior:

- Walk name uses `EN_WALK_NAME`.
- Walk fade uses `walk_fading(plat_ms())`.
- During key change, an arrow from the previous root to the new root fades.
- Fade time uses `wk_fade_ms()` and `wk_t0`.

Pending: exact `draw_walk()` body and exact arrow geometry.

## Engine fields used by visual code

Known visual/engine fields already observed or mapped:

`en_bars`, `en_tr_cue`, `en_song_be`, `en_song_bo`, `en_song_b0`, `en_song_ph`, `en_song_ask`, `en_echo_ms`, `en_echo_pk`, `en_echo_g`, `en_echo_in`, `en_hit_vel`, `en_hits`, `en_stabs`, `en_kick_v`, `en_nz_pat`, `en_nz_vel`, `en_nz_step`, `en_nz_t60`, `en_drum_pos[0]`, `en_spec`, `en_spec_w`, `en_scope`, `en_scope_w`, `en_nev_p`, `en_nev_k`, `en_nev_s`, `en_loop_pos`, `en_loop_glow`, `en_frozen`, `en_playing`, `en_phrase_bar`, `en_drift`, `en_section`, `en_lane`, `en_lane_sh`, `en_lane_op`, `en_stab_thr`, `en_stab_v`, `en_stab_t60`, `en_bass_gate`, `en_bass_off`, `en_lfo_w`, `en_lfo_bars`, `en_lfo_tr`, `en_lfo_wv`, `en_lfo_wd`, `en_lfo_reach_of`.

Known engine exports possibly unused by `ui.c`, pending verification: `en_hat_v`, `en_bass_level`, `en_bass_octn`, `en_arc`.

## Set slots and keyboard

Known routing: `draw_slots()` is called from the main draw path in `draw_main()`, in the slots/set-list context. Exact view condition still pending.

`draw_slots()`:

- Loop mode: `loop = (proj.par[P_PMODE] & EN_PLOOP) != 0`.
- Slot count for highlighting: `n = loop ? prog_count() : EN_NPROG`.
- Draws `EN_NPROG` slot rectangles.
- Slot geometry, two rows of four slots:
  - `x = 12 + (i & 3) * 55`
  - `y = 30 + (i >> 2) * 46`
- Slot states:
  - `filled = !slot_is_gap(i)`
  - `now = en_playing && i == en_prog_pos && n`
  - `sel = i == ui.slot`
- Selected slot accent panel:
  - `cv_round(x - 2, y - 2, 54, 38, 5, K_ACC)`
- Slot panel:
  - `cv_round(x, y, 50, 34, 4, now ? K_PAD : filled ? K_PANEL : mix(K_BG, K_PANEL, 6))`
- Slot number label:
  - digit `'1' + i`
  - position `x + 3`, `y + 1`
  - font `FONT_XS`
  - color `now ? K_BG : K_DIM`
- Filled slot label:
  - text from `slot_label(i, nm)`
  - centered at `x + 25`, `y + 11`
  - font `FONT_B` if width fits `46`, otherwise `FONT_XS`
  - color: current slot `K_BG`, walk slots `K_PAD`, ordinary filled slots `K_TEXT`
- Empty-but-current slot:
  - if `i < n`, centered text `(HOLDS)`
  - position `x + 25`, `y + 13`
  - font `FONT_XS`
  - color `now ? K_BG : K_DIM`

Keyboard under slots:

- Constants:
  - white pitch classes: `WK[7] = {0, 2, 4, 5, 7, 9, 11}`
  - keyboard origin: `X0 = 15`, `Y0 = 116`
  - white key size: `WW = 11`, `WH = 24`
  - black key size: `BW = 7`, `BH = 14`
- Slot chord notes:
  - `slot_notes(ui.slot, nt, &held)` returns note count `nn`
  - `held` makes the key color dimmer: `mix(K_BG, c, 9)`
- Key color base:
  - scans backward from `ui.slot` to the nearest non-gap slot
  - if that slot is a walk slot, color is `K_PAD`
  - otherwise color is `K_TEXT`
- White keys:
  - 19 white keys, `w = 0..18`
  - MIDI note: `48 + 12 * (w / 7) + WK[w % 7]`
  - key rectangle: `cv_rect(X0 + w * WW, Y0, WW - 1, WH, lit ? c : mix(K_BG, K_DIM, 6))`
  - root marker: small disc radius `2` at the key bottom, color `K_BG`
- Black keys:
  - black-key slots run `w = 0..17`
  - skip after E and B: `w % 7 == 2 || w % 7 == 6`
  - MIDI note: `48 + 12 * (w / 7) + WK[w % 7] + 1`
  - dark rim: `cv_rect(X0 + (w + 1) * WW - 2 - BW / 2, Y0, BW + 2, BH + 1, K_BG)`
  - black key body: `cv_rect(X0 + (w + 1) * WW - 1 - BW / 2, Y0, BW, BH, lit ? c : mix(K_BG, K_PANEL, 10))`
  - root marker: small disc radius `1` at `Y0 + BH - 4`, color `K_BG`

Pending: exact `EN_NPROG`, `slot_is_gap()`, `slot_is_walk()`, `slot_label()`, and `slot_notes()` helper details.

## Pending visual sections to append

Initial commit intentionally leaves these pending, to be appended one at a time:

- exact `wave_ring()` geometry used by `draw_ripples()`
- exact `SONG_HUE` color table used by `draw_tape()`
- exact `ln_col()` colors used by `draw_song_lane()`
- exact `EN_NPROG`, `slot_is_gap()`, `slot_is_walk()`, `slot_label()`, `slot_notes()`
- exact `draw_header()`
- exact `draw_knobs()`
- exact `draw_oct()` / `draw_big()`
- exact `draw_grid()` / effects grid geometry
- exact `draw_ask()` / `draw_out()`
- exact `draw_walk()`
- exact `SC_*` and `SP_*` values

## Dust wall (haboob)

The HABOOB picture's floor: a band of blown sand along the bottom of the ripple picture, drawn by `draw_dust_wall()` under `#if HABOOB_DUST` (`ui.c:3587-3699`), first in the picture branch after `cv_clip(0, PIC_Y1)` (`ui.c:6142`) so the specks, puffs, orbits and chord name all lie over it. Not drawn on the FM / chord-filter / LFO pages or the scope / spectrum / tape screens, and those pages' signatures do not take it either (`ui.c:6098-6113`).

Known behavior:

- Full height `WALL_H 14` px above `PIC_Y1 90`; the band's bottom row is the picture's last drawn row (`PIC_Y1 - 1` = coord 89, screen row 113), two rows above `LN_Y0 94`.
- Top edge (`wall_col`, `ui.c:3612`): lattice `WALL_LATT 9` smoothstepped between `wall_hash` cells, plus a ragged `WALL_RAG 3` px step; amplitude clamped `0.714 .. 1.00` (dunes `10 .. 14` px); heights from hashes of the column's own place, never `frand()`.
- Drift: the lattice index is `x - now * WALL_WIND / 1000`, `WALL_WIND 8` px a second, while playing; no drift stopped.
- Breath: height `* (1 - WALL_FLOOR * min(en_duck, 1))`, `WALL_FLOOR 0.70` (30 % left at a full duck); `en_duck` is read from the engine once a frame and never written here. Stopped: flat `WALL_SETTLE 3` px.
- Color: `mix(K_BG, K_NOISE, step)` with `WALL_BODY 3` for the body and `WALL_CREST 6` for a lit crest band (2 px on a run of 5 px or more, else 1), unchanged by the duck; settled and stopped they are dimmed by `WALL_DIM 7` of the 16 steps. Measured: body `(49, 44, 32)`, crest `(82, 76, 57)`, settled `(24, 24, 16)` and `(32, 36, 24)`.
- Runs: columns merge on height *and* heat offset - `dxv[h]` (`ui.c:3657-3658`) gives the 14 rows their wobble, `bands[h]` (`ui.c:3659-3661`) counts the runs at each merge tolerance with the same `wall_run()` that draws them (`ui.c:3628-3645`), each run drawn at its shallowest column and split into crest / body pieces only where the offsets change, runs at either screen edge reaching `WALL_EXT 2` px past the edge so a shifted row cannot open a gap. Budget `WALL_RECTS 240` `cv_rect` a frame (`ui.c:3590`). Sweeping the walk (`/tmp/opencode/shim/rects.c`, 200 drift phases x 286 wave phases x 16 breaths x `amp` 0/1/2): worst 95 rects, tolerance 1 throughout, no frame over budget; dry, 26 rects wide open and 2 ducked flat.
- Signature: `draw_main` hashes the duck in 17 steps, the drift in whole px and the heat shimmer (`shim_sig`, 16 steps of its cycle plus its px size) for the pages that draw this picture only (`ui.c:6098-6113`). With `amp` 0 the shimmer term is 0, so the plate's own faint loop costs the picture no redraws: `cmp-lo.amb` (playing, Reverb shut) 78 blits here and 78 in the pre-shimmer build, three runs each; the stopped script 118 both ways. `first.amb` blits are not evidence - 1082/1096 here, 1075/1081 in the pre-shimmer build, the same binary varying run to run.
- Heat shimmer: `ui.c:3492-3535`, driven by the engine's `en_rev` - see "Heat shimmer (haboob)" below. The wall is where it reads most.
- Host probe: `duckshot FILE THRESH` / `duckflat FILE THRESH` shoot the wall at a duck crossing a frame after it, and report the wall's px there (`host/amb_host.c:666-721`); `expect duck` reads `en_duck` x100. `revwatch`, `revstats`, `revshot FILE [THRESH]` and `revdry FILE [THRESH]` (`host/amb_host.c:727-775`, polled at `host/amb_host.c:1198`) watch the reverb the same way and print the shimmer's px; `expect rev` / `revmax` / `revpeakms` / `revmin` read `en_rev` x100 (`host/amb_host.c:1556-1561`).
- `HABOOB_DUST 0`: no wall, no drawing, no signature terms, `SHIM_AMP` 0, and the probe reports `the wall 0 .. 0 px` and `the shimmer 0 .. 0 px`.

## Heat shimmer (haboob)

The air over the dust wobbling sideways with the plate's own reverb: `ui.c:3492-3535`, inside `#if HABOOB_DUST`, driven by the engine's read-only export `en_rev` (`amb.c:798`, `amb.c:6582`, `amb.h:372`) and by nothing else in the engine.

Known behavior:

- Size (`shim_amp`, `ui.c:3508-3519`): `SHIM_AMP (HABOOB_DUST ? 2 : 0)` px at the plate's fullest times `en_rev` clamped `0 .. 1`, rounded to whole px - so 0, 1 or 2 px, since whole px is the finest the screen has. Read once a frame and gated `en_playing` in each of its three users (`ui.c:3652` the wall, `ui.c:3708` the ripples and their puffs, `ui.c:6105` the picture's signature), so stopped air is still air and the signature always agrees with what is drawn.
- Shape (`shim_dx`, `ui.c:3520-3527`): `sin((now % SHIM_T) * 2*pi/SHIM_T + row * SHIM_K) * amp`, whole px - `SHIM_K 0.3f` radians a row (a wave about 21 px tall, so the wall bends as it sways), `SHIM_T 2000u` ms to creep past, `fm_sinf`, never `frand()`, the same offset for the whole of a row.
- Users: the wall's 14 rows (`dxv[]`, `ui.c:3657-3658`, and the runs banded by them), and one offset per grain in `dust_puff` (`ui.c:3536-3564`). The noise specks (`draw_specks`) are not shimmered, and nothing outside `#if HABOOB_DUST` is.
- Cadence (`shim_sig`, `ui.c:3528-3535`): the wave in `SHIM_PH 16` steps of its cycle - a step every 125 ms, the same beat at which `WALL_WIND 8` px/s moves a px - and its px size above those, hashed into the picture's signature at `ui.c:6109`. `amp` 0 gives 0, so a dry plate adds no redraws (see the Dust wall signature bullet).
- Engine export: `en_rev` is the plate's own output magnitude - `rabs` summing `|0.5*(wl+wr)|` per sample (`amb.c:6285`, `amb.c:6409`), meaned over the chunk into `pl_lev` (`amb.c:3284`, `amb.c:6492`) - scaled `128.0f`, clamped `0 .. 1` and eased over ~0.45 s next to `en_duck` (`amb.c:6582`). Nothing is fed back to the audio: `tests/scenarios/first.amb`'s `first.wav` is `a3e3b41f894866cc5e162a75fdaa2099`, as it was.
- Levels, host-measured (`revwatch` + `revstats` over a 10 s pattern, x100): Reverb 0 -> `0`; Reverb 64 -> `7 .. 41`, i.e. 0 .. 1 px of shimmer; Reverb 127 -> `19 .. 98`, i.e. 0 .. 2 px. `24.0f` (the first cut, since re-measured) gave `1 .. 8` and `5 .. 28` - all under one px once the size is quantized, so it could not read.
- Shots (`build/scenarios/look-shimmer/`, scratch scripts `/tmp/opencode/shim/shot-*.amb`): `shut.png` (Reverb 0, `the shimmer 0 .. 0 px`), `med.png` (64, `0 .. 1`), `full.png` (127, `0 .. 2`), `stopped.png` (playing at 127, then `tap PLAY`, then 3000 ms: `reverb 4`, 0 px). Against the pre-shimmer build at the same moment the dry playing shot and the stopped shot are identical, 0 of 57 600 px; `med.png` against `shut.png` differs in 136 px, 8 of them in the wall band (rows 100..113) and the rest in the puff rows 36..94; `full.png` against `shut.png` in 239 px, 16 in the wall band, the wall rows shifting +1 or +2 px and the `2x2` grains with them.

Pending:

- the shimmer's px on the FM-1 itself (measured through `amb_host` so far, not on hardware)
- `SHIM_AMP` / `SHIM_K` / `SHIM_T` against the ear as well as the picture: only the picture has been checked

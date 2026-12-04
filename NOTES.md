# DDT Box code mapping notes

Context: DDT Box is a DUB-1 fork. It should replace the generative/self-playing behavior with a step sequencer and live performance controls while keeping the core dub engine useful. Priorities: control the chord stab plus its delay/reverb; make kick ducking control sub bass and echo/reverb returns; keep rhythm simple but humanized.

## Engine map

- `firmware/src/dsp/amb.c`: core engine, 6615 lines.
- `firmware/src/dsp/amb.h`: public engine API, parameter enum, chord/layer model, 530 lines.
- `firmware/src/dsp/amb.c` line 40: `PARAMS[]` maps enum names to engine fields.
- `post()` at `amb.c:730`: queues engine changes instead of mutating engine state directly.
- `post()` helpers near `amb.c:743`: `en_set`, `en_pool`, `en_play`, `en_next`, `en_freeze`, `en_seed`, `en_panic`, `en_clock`, `en_regrow`, `en_mute`, `en_perf`, `en_fx`, `en_macro`, `en_lock`, `en_outro`, `en_siren`.
- `drain()` at `amb.c:4670`: processes queued engine changes.
- `apply()` at `amb.c:4003`: applies queued parameter and function commands.
- `en_init()` at `amb.c:4473`: initializes engine state.
- Sections: `section_set()` at `amb.c:2732`; engine section enum is `SEC_FULL`, `SEC_BREAK`, `SEC_GROOVE`, `SEC_THIN` in `amb.h:327`.
- Stab pattern functions: `stabs_home()` at `amb.c:1847`, `stabs_evolve()` at `amb.c:1855`, `stabs_bar()` at `amb.c:1868`.
- Chord voicing: `voice_chord()` at `amb.c:1366`, `en_chord_tones()` at `amb.c:615`, `en_voicing()` at `amb.c:621`.
- Duck state: `duck_x`, `duck_d`, `duck_depth`, `duck_rel`, `duck_xb`, `duck_db`, `duck_relb` around `amb.c:1284`.
- Duck parameter application: `P_DUCK` case in `apply()` around `amb.c:4083`.
- Duck processing in render/mix: around `amb.c:6342`.
- Swing state: `swing` at `amb.c:1267`; `P_SWING` applied around `amb.c:4021`.
- Echo/delay/reverb storage: `dl_t dl[L_N]` around `amb.c:3262`; `reverb()` around `amb.c:3292`.
- Main render/mix pass: `render_chunk()` around `amb.c:6261`.

## Generative and arrangement logic

- Transport grid: `tick()` at `amb.c:3121` runs once per sixteenth; `clock_pulse()` at `amb.c:4531` drives it and waits for swing-delayed sixteenths.
- Bar boundary: `bar_start()` at `amb.c:2916` runs at step 0 of a bar. It updates song place, section, kick shape, hats, noise pattern, phrase plan, chord change timing, stab patterns, and drum/bass bar patterns.
- Song placement: `song_bar()` at `amb.c:2297` moves `song_ph` through `EN_SG_OFF`, `EN_SG_INTRO`, `EN_SG_MAIN`, `EN_SG_OUTRO`, `EN_SG_END` (`amb.h:239`). Song bar targets are `song_b0`, `song_bo`, `song_be` around `amb.c:2151-2154`.
- Section behavior: `section_set()` at `amb.c:2732` changes mix/effects by section. `section_pick()` at `amb.c:2779` chooses the next section from Motion, Energy, current section, and section age.
- Phrase plan: `phrase_plan()` at `amb.c:2832` draws phrase velocity and lateness into `ph.vel[]` and `ph.late[]`. `ph_bar()` at `amb.c:2848` converts the phrase plan into this bar's kick/shaker/open hat/bass patterns.
- Pattern thinning: `ph_thin()` at `amb.c:2815` keeps a subset of pattern steps using a phrase seed; `ph_u()` at `amb.c:2803` and `ph_hash()` at `amb.c:2808` make the phrase random stable across bars.
- Kick shape selection: `kick_draw()` at `amb.c:3035` selects the kick shape for the next phrase based on Density, Motion/Vary, section, and song placement.
- Humanization: swing is applied in `clock_pulse()` around `amb.c:4533` and in tick timing around `amb.c:5727`. Phrase velocity/lateness are generated in `phrase_plan()` around `amb.c:2842`.
- Existing pattern mode: `P_DMODE` selects user-pattern mode around `amb.c:2893`, `amb.c:3069`, `amb.c:3081`, `amb.c:3095`, and `amb.c:4019`.
- Existing user pattern storage: `P_DPAT0` through `P_DPAT4`, `P_DACC0` through `P_DACC4`, `P_DCH0` through `P_DCH4`, and `P_DACCENT` in `amb.h:89-91`. These are 16-step pattern bits, per-step accent bits, per-step chance values, and a global unaccented level reduction.
- Pattern hit logic: `dpat()` at `amb.c:3069` chooses user pattern bits or generated pattern; `dhit()` at `amb.c:3106` applies per-step chance and accent to drum velocity.
- Screen lanes: `lanes()` at `amb.c:3072` builds `en_lane[0..5]`, stab velocity, kick velocity, and hat velocity for display. These lanes are useful for mapping a future step sequencer to the existing engine.

## Stab and chord voice

- Chord model: `amb.h:3-11` describes the lead as `CHORD`: four voices struck together on a Euclidean pattern through a resonant low-pass, with echo and plate sends.
- Voices: `stab_t` at `amb.c:1169` holds two oscillators, note, and MIDI note per voice. `EN_NPAD` is 4 in `amb.h:34`.
- Voice table: `CV[]` at `amb.c:1198` sets attack, decay, filter envelope, FM ratio, FM index, and gain. Voice enum at `amb.c:1197`: `CV_SAWS`, `CV_KEYS`, `CV_ORGAN`, `CV_PAD`, `CV_BELL`, `CV_WHEEL`, `CV_NOISE`.
- Pan/spread: `STAB_PAN[]` at `amb.c:1189` and left/right gain tables around `amb.c:1190` spread the four chord voices.
- Chord voicing: `voice_chord()` at `amb.c:1366` fills `chord_pcs[]`, `stab[i].note`, `en_chord[i]`, `en_chord_root`, and `en_chord_n`. It uses either written progression slots or scale degrees.
- Chord change: `chord_change()` at `amb.c:1603` advances to the next chord/slot; `bar_start()` calls it around `amb.c:3007` when Drift or a chord change is pending.
- Stab pattern state: `stab_k`, `stab_kb`, `stab_rot`, and `stab_home` around `amb.c:1840` store the stable home pattern before bar gaps.
- Stab home pattern: `stabs_home()` at `amb.c:1847` converts the `Stabs` parameter into a count and Euclidean pattern using `en_euclid()`.
- Stab pattern evolution: `stabs_evolve()` at `amb.c:1855` rotates the pattern or changes its count; called from `bar_start()` around `amb.c:3013`.
- Bar stab mask: `stabs_bar()` at `amb.c:1868` applies section behavior and random gaps, then sets `en_stab_pat` around `amb.c:1891`.
- Stab trigger in the grid: `tick()` checks `en_stab_pat` at `amb.c:3186`; velocity is randomized around `amb.c:3193`, and `stab_fire()` is called unless the chord is muted.
- Stab fire: `stab_fire()` at `amb.c:1901` starts the chord voice envelopes, FM/detune values, MIDI note, `st_env`, `st_fenv`, `st_throw`, `en_stab_vel`, `en_stab_thrown`, and echo throw state.
- Stab render: `render_stabs()` at `amb.c:4978` draws the four voices, their envelope, filter, pan gains, and FM state. `render_chunk()` calls it at `amb.c:6291`.
- Echo throw: a thrown stab raises `st_throw` in `stab_fire()` around `amb.c:1930`; `render_stabs()` decays it around `amb.c:5131`; echo code gives throws extra echo send/head/feedback around `amb.c:3540`, `amb.c:3564`, and `amb.c:5927`.

## FX, ducking, percussion, and noise

- Echo state: `echo_send`, `rev_send`, `echo_len`, `echo_len_t`, `echo_fb`, `ein_gain`, `echo_t60` at `amb.c:1303`; `fb_cap` at `amb.c:1304`; tape band-pass constants `tape_lpc` and `tape_hpc` around `amb.c:1307`.
- Echo parameter application: `P_ECHO` sets `echo_send` around `amb.c:4028`; `P_ETIME` calls `echo_time()` around `amb.c:4029`.
- Echo time: `echo_time()` at `amb.c:3404` recalculates echo length, feedback from `echo_t60`, and tape limits.
- Echo loop: `echoes()` at `amb.c:3491` runs the tape echo: delayed heads, wow, throw-only second head, feedback filtering, and feedback boost. `render_chunk()` calls it at `amb.c:6349`.
- Echo sends: layer renders accumulate `esend[]`, `rsend[]`, and `tsend[]` before `render_chunk()`; `render_chunk()` combines echo inputs at `amb.c:6349` and echo gain at `amb.c:6269`.
- Throw feedback boost: `thr_mx` is declared around `amb.c:883`, calculated around `amb.c:6537`, and used to push echo feedback toward `THR_FB` around `amb.c:3542`.
- Plate/reverb: Dattorro plate starts at `amb.c:3242`; delay-line table `dl_t dl[L_N]` is at `amb.c:3262`; `reverb()` at `amb.c:3292` implements predelay, diffusers, modulated allpasses, damping, cross-feedback, and stereo taps. `render_chunk()` runs it at `amb.c:6375-6387`.
- Cloud/granular reverb: `amb.c:3570` describes the cloud based on JIANT; `render_chunk()` calls `cloud()` around `amb.c:6373`, feeds cloud grains into the plate, and blends the plate back into the cloud line.
- Duck state: `duck_x`, `duck_d`, `duck_depth`, and `duck_rel` at `amb.c:1284`; bass-specific `duck_xb`, `duck_db`, and `duck_relb` at `amb.c:1285`.
- Duck application: `P_DUCK` sets `duck_depth` around `amb.c:4083`; release coefficients are initialized around `amb.c:4509`.
- Kick duck trigger: in `tick()`, when the kick hits, `duck_x` and `duck_xb` are raised around `amb.c:3162`.
- Duck mixing: `render_chunk()` advances duck envelopes around `amb.c:6342`; `dg` lightly ducks the general mix/echo/plate path, while `dgb` deeply ducks the separate bass bus `bassb[]` around `amb.c:6399`.
- Strike echo-return duck: `ec_dk` and `ec_dd` are declared around `amb.c:1184`; `stab_fire()` sets `ec_dk` around `amb.c:1920`; `render_chunk()` ducks echo returns around `amb.c:6352`. Throws override this partially using `st_throw` and `thr_mx`.
- Percussion voices: `EN_NDRUM` is 5 in `amb.h:33`: kick, shaker, open hat, rim, clap. `drum_t drum[EN_NDRUM]` is at `amb.c:1265`; generated patterns `drum_pat[EN_NDRUM]` at `amb.c:1266`; current bar patterns `bar_k`, `bar_sh`, `bar_op` at `amb.c:1332`.
- Drum firing: `drum_fire()` at `amb.c:1998` starts a drum voice; `drum_hit()` at `amb.c:2042` applies per-phrase hat lateness before calling `drum_fire()`. `tick()` triggers kick/shaker/open hat around `amb.c:3157-3172` using `dhit()` chance and accent.
- Drum render: `render_drums()` at `amb.c:5337` renders the drum voices; `render_chunk()` calls it at `amb.c:6313`.
- Bass render: `render_bass()` at `amb.c:5155` renders the sub bass bus; `render_chunk()` calls it at `amb.c:6297`.
- Noise/crackle: `crackle_vol` at `amb.c:1308` is set by `P_CRACKLE` around `amb.c:4081`. `noise_step()` at `amb.c:5687` handles grid clicks/character hits; `render_crackle()` at `amb.c:5739` renders the vinyl bed. `render_chunk()` calls it at `amb.c:6323`.
- Kick rumble: `P_RUMBLE` around `amb.c:4170`, `rumble_block()` at `amb.c:4864`, and the call in `render_chunk()` at `amb.c:6336` provide the low rumble bus built from the kick.

## FM-1 app, controls, and pages

- Hardware input counts: `FM1_NKEY` is 41 in `firmware/hal/fm1_input.h:45` (ids 0-13 buttons, 14-40 note keys); `FM1_NENC` is 7 in `firmware/hal/fm1_input.h:46`.
- Panel abstraction: `NB` is 14 buttons in `firmware/src/app/plat.h:21-22`: `B_FX`, `B_SEL`, `B_ENV`, `B_LFO`, `B_EDIT`, `B_GLO`, `B_HOME`, `B_SAVE`, `B_ARP`, `B_SEQ`, `B_PLAY`, `B_REC`, `B_OCTDN`, `B_OCTUP`.
- Panel encoders: `NE` is 7 in `firmware/src/app/plat.h:23`: `EN_SELECT`, `EN_ALGO`, `EN_PRESET`, `EN_K1`, `EN_K2`, `EN_K3`, `EN_K4`. `panel.c` names them SELECT, ALGORITHM, PRESETS, KNOB 1-4 around `firmware/src/app/panel.c:8-9`.
- Note keys: `NKEYS` is 27 in `firmware/src/app/plat.h:25`, F3 through G5. `plat_keys()` returns the held note-key bits in `firmware/src/app/plat_fm1.c:16`.
- Audio master: `plat_master()` is declared in `firmware/src/app/plat.h:31` as the MASTER pot value 0-4096.
- Views/pages: `ui.c` defines `NPAGES` = 7 primary pages and `NVIEWS` = 32 total views around `firmware/src/app/ui.c:38-40`. `VIEW_NAME[]` has 32 names around `firmware/src/app/ui.c:54-58`.
- Primary page buttons: `VIEW_BTN[]` maps page views to panel buttons around `firmware/src/app/ui.c:60-63`: HOME to Form, ENV to Chord, ARP to Pings, LFO to Bass, SEQ to Drums, FX to Dub, GLO to Setup, SAVE to Noise. `B_SEL` opens the Arrangement/performance view (`V_PERF`) around `firmware/src/app/ui.c:1644`.
- Knob mapping: each page exposes four knobs through `VIEW_KNOB[NVIEWS][4]` around `firmware/src/app/ui.c:189-245`. `vknob()` selects the page knob around `firmware/src/app/ui.c:256-258`.
- UI knob codes: `K_LEDS`, `K_CPU`, `K_NONE`, `K_SLOT`, `K_CQ`, `K_CX`, `K_LANE`, `K_LCH`, `K_FILTER`, `K_DUB`, `K_ENERGY`, `K_SPACE`, `K_KSHAPE`, `K_PLAY`, `K_WALK`, `K_LOAD`, `K_VALUES`, `K_SPITCH`, `K_SRATE`, `K_SDEPTH`, `K_SECHO`, `K_TRANS`, `K_CUES`, `K_STORE` are declared around `firmware/src/app/ui.c:163-184`.
- Sending knobs to engine: `knob_set()` at `firmware/src/app/ui.c:919` stores project state and calls `en_set(k, v)` around `firmware/src/app/ui.c:932`. `turn()` at `firmware/src/app/ui.c:1018` handles encoder steps and acceleration.
- Pattern page: the Drums button can open Pattern (`V_PAT`). Its four knobs are `K_LANE`, `P_DACCENT`, `K_LCH`, `P_DMODE` in `VIEW_KNOB` around `firmware/src/app/ui.c:217`. The pattern UI comment around `firmware/src/app/ui.c:1534-1536` says KNOB 1 chooses lane, white keys toggle steps, a black key held with a white key accents that step, KNOB 2 sets accent strength, KNOB 3 sets lane chance, KNOB 4 selects Auto or Pattern.
- Pattern data writes: pattern editing writes `P_DPAT0 + lane`, `P_DACC0 + lane`, and `P_DCH0 + lane` in UI code around `firmware/src/app/ui.c:973`, `firmware/src/app/ui.c:1561-1565`, and `firmware/src/app/ui.c:1555-1556`.
- Performance controls: `PERF_KEY`, `PERF_NAME`, `PERF_MBIT`, `PERF_FX`, and `PERF_BTHR` around `firmware/src/app/ui.c:1156-1176` describe key assignments: white keys 1-6 mute parts, some black keys trigger throws/solos, and four siren keys use black keys A#4, C#5, D#5, F#5.

## Flash saving

- Low-level flash support already supports both expected 1 MiB parts: `FL_JEDEC_OK(id)` accepts `0x856014u` and `0xB36014u` in `firmware/hal/fm1_flash.h:148`; the UC25HQ80 comment is around `firmware/hal/fm1_flash.h:145`.
- Boot checks the flash part and sets `flash_ok` in `firmware/src/main.c:51` and `firmware/src/app/main_fm1.c:268`. If `flash_ok` is false, platform save/load helpers fall back to no-flash/RAM behavior in `firmware/src/app/plat_fm1.c:87-117`.
- Platform storage API: `firmware/src/app/plat.h` defines legacy object IDs `OBJ_PROJ`, `OBJ_PANEL`, `OBJ_NOBJ` around line 44, and frame-store kinds `FS_WORK`, `FS_SET`, `FS_SONG`, `FS_SOUNDS`, `FS_INBOX` around line 52.
- Legacy A/B object storage lives in `firmware/src/storage.c` lines 4-172: each object uses an A/B sector pair, `ST_SECTOR` is 4096, payload begins at offset 256, and the 32-byte `st_hdr_t` header is written last as the commit record.
- Legacy object addresses: `OBJ_PROJ` is at `0xFC000` and `OBJ_PANEL` at `0xDC000` around `firmware/src/storage.c:73-75` and `firmware/src/app/plat.h:44-45`.
- 1.5.0 working saves use the frame store, not `OBJ_PROJ` directly: 17 frames of 16 KB live at `0x97000` through `0xDAFFF` in `firmware/src/storage.c:175-191`.
- Frame constants: `FS_BASE` is `0x97000u`, `FS_N` is 17, `FS_SIZE` is `0x4000u`, `FS_MAX` is 16128 bytes, and `FS_PREP` is 2 pre-erased frames around `firmware/src/storage.c:187-193`.
- Frame saving is versioned: each frame has a header with magic `D1FR`, kind, index, sequence, length, payload CRC, and header CRC; the valid version with the highest sequence wins. See `FS_MAGIC` and comments at `firmware/src/storage.c:175-188`, and `fs_seal()` at `firmware/src/storage.c:441-463`.
- `plat_fs_prepare()` pre-erases two frames while stopped so a later save during playback only programs pages: `firmware/src/storage.c:496-519` and `firmware/src/app/plat_fm1.c:111-116`.
- `project_save()` is declared in `firmware/src/app/app.h:207` and implemented around `firmware/src/app/project.c:1710`; it writes the current WORK project through `plat_fs_begin(FS_WORK, 0, total, may_erase)` and `plat_fs_commit()` around `firmware/src/app/project.c:1545-1556`.
- `project_load()` scans the frame store, prefers `FS_WORK` versions, and can migrate a 1.4 `OBJ_PROJ` save into WORK around `firmware/src/app/project.c:1662-1692`.
- Set saving uses `FS_SET` indexes 0-7: `PLAT_FS_SETS` is 8 in `firmware/src/app/plat.h:54`; `project.c` writes stored sets through `plat_fs_begin(FS_SET, ix, total, 1)` around `firmware/src/app/project.c:1837-1839`.
- USB/set transfer uses the frame store and can hold a frame while the user confirms: `setwire.c` finds `FS_SET`/`FS_WORK` frames around `firmware/src/app/setwire.c:223-596`.
- For DDT Box, the main flash-saving takeaway is that saved state already lives in the WORK frame-store container. Future step-sequencer data should extend the saved project/container model rather than replace the flash layer.

## Build status

- Ran `./build.sh` once on 2026-12-01; the build succeeded and produced:
  - `build/amb.bin`: 321044 bytes.
  - `build/loader/ota.bin`: 6819 bytes.
  - `build/amb.fwsc`: 609975 bytes.
- Ran one host scenario once with `build/host/amb_host tests/scenarios/pattern.amb build/scenarios/pattern-continuation`.
- The `pattern.amb` scenario passed its checks, including pattern page controls, step toggles, accents, lane selection, chance, Auto/Pattern switching, and store writes.
- Host scenario timing: 12788 ms simulated, 232 blits, render 0.6% of real host time.
- No code or feature changes were made for this status check.
- Known upstream flaky test remains noted: `tests/host/dub1_sets_test.mjs`; it was not investigated or fixed.

## Stab lane progress

- Engine params P_DPAT5, P_DACC5, P_DCH5 added last in the enum, at 170-172, so every earlier parameter keeps its saved place; P_NPARAMS is now 173 (firmware/src/dsp/amb.h:190, the PARAMS[] row at firmware/src/dsp/amb.c:98).
- EN_NPLANE is 6, lane 5 the stabs' (firmware/src/dsp/amb.h:34); the accessor macros DPAT_PARAM(l), DACC_PARAM(l), DCH_PARAM(l) map lanes 0-4 to the drums' slots and lane 5 to the new three (firmware/src/dsp/amb.h:198-200).
- dhit() reads a lane's chance and accents through those macros, so lane 5 shares the drums' chance and accent semantics (firmware/src/dsp/amb.c:3108-3117).
- Play: Pattern fires stabs from lane 5's steps in tick(), chance and accent applied by dhit(5, ..), and a step the chance drops is not recorded in en_stab_v; Auto still plays the generated en_stab_pat, bit for bit as before (firmware/src/dsp/amb.c:3188-3207).
- Still open at that point: the Pattern page for lane 5, the three params in the save formats and the pieces' recipes, tests. ./build.sh succeeded (amb.bin 321204 B, amb.fwsc 609975 B). All four are done now: the engine's params and firing (afce99f), the page's sixth lane (7cd1089), format 38 with the recipes and the twins (1a8553c, fc69a48), and the lane's scenario with the host's probes (34091ed) - its audio at build/scenarios/stab_lane/stab_lane.wav. What is left on the stab lane is only the recorded reds it shares with the rest of the suite (the sets and the cue fixture still format 37: `cue-editor`, `make-set`; `amb` at tests/host/amb_test.c:1790; `dub1-set` / `dub1-sets`), and the fork's own next work (the step sequencer over the six lanes and the live performance controls, per DDT Box design) - none of it started.
- The Pattern page now has the STAB lane: KNOB 1 K_LANE runs 0-5 (firmware/src/app/ui.c:794) with LANE_NAME[EN_NPLANE] saying "Stab" (firmware/src/app/ui.c:187) and the row shown "STAB" in K_PAD (firmware/src/app/ui.c:5024-5025); KNOB 3's chance reads and writes lane 5's P_DCH5 through DCH_PARAM (firmware/src/app/ui.c:750, 974).
- Steps, accents and the first edit's take-over all go through DPAT_PARAM / DACC_PARAM, not P_DPAT0 + lane arithmetic (pattern_key, firmware/src/app/ui.c:1546-1585); lane_steps shows the bar's generated en_stab_pat for lane 5 while Play: Auto (firmware/src/app/ui.c:1541-1545).
- draw_pattern: six rows, still 17 px apart, the STAB row its own colour, the playhead 102 tall (15 .. 116) and the bottom line down at 124 (firmware/src/app/ui.c:5022-5055); checked on the host's shot - lane 5's lit panel rows 96 .. 112, its label and steps clear of the text below.
- ./build.sh succeeded (amb.bin 321332 B, amb.fwsc 609975 B). tests/scenarios/pattern.amb: 16 of its 17 expectations pass, and the one that fails (`expect store_writes >3`, got 2) fails identically at 13b7785 with ui.c untouched (12788 ms, 231 blits) while passing on main (store_writes 4) - afce99f's three new params broke the boot's saves (one store write by 3 s in), left for the save-format lane.
- Save format 38 (firmware/src/app/app.h:19): 173 parameters written. The store_writes failure was the param count, as suspected: NPAR37 = NPAR36 = 170 (app.h:183-185) and npar_of's `f <= 37u ? NPAR37` (firmware/src/app/project.c:982), so a 37 or 36 save, WORK or set, keeps its own 170 values instead of being read 3 short - which is what refused the baked saves (-4) and stopped the boot's writes.
- A 37 or older save's stab lane comes from the piece's recipe (newpar: 0 steps, 0 accents, chance 100), and the eight PIECES recipes now end with `0, 0, 100` (firmware/src/dsp/amb.c:139-254), so an untouched 1.5.0 piece upgrades with lane 5 empty and every stab played; recipe_prints.h regenerated (its 41st print, n 173) so such a piece is still known as never changed.
- Twins regenerated from the firmware: web/dub1cuetables.js (format 38, npar 173, the three new params as cue targets, as the drum lanes' steps, accents and chance are), and tests/scenarios/*.amb's 36 `expect format 37` lines read 38 (9 files; the older formats' own `storeNN` / `refmt` checks untouched).
- tests/scenarios/pattern.amb passes (store_writes 4, was 2) and tests/scenarios/container.amb passes its lot, the 30 .. 36 round trips and the 20000-case fuzz (3738 read, the rest refused); tests/host/work-1.5.0*.dub1 left at format 37 on purpose - they are the upgrade path. ./build.sh: amb.bin 321396 B, amb.fwsc 609975 B.
- Still open: sets/*.dub1 and tests/host/cues-edited.dub1 are 37, so `cue-editor` and `make-set` fail (web/dub1cues.js's `new Edit(sets/winter-set.dub1)`: "made by an older DUB-1 (format 37): cues need format 38"; web/dub1makeset.js the same for a source) - re-make the three sets with tools/make_sets.sh, then tests/host/cue_editor_test.mjs --write for the fixture. Red here exactly as at 789a0b1, so not from this change: `amb` (tests/host/amb_test.c:1790, the drums' trim 0 11 14, held 0), and the sxpipe set-protocol tests `dub1-set` / `dub1-sets` (the simulator never answers HELLO in this environment).
- tests/scenarios/stab_lane.amb (new): the STAB lane end to end on the Pattern page. Play: Pattern is chosen first (spin K4 1, par105 1) so the first edit's take-over does not happen and lane 5 is written exactly as programmed: `tapkey w0`, `key b0 down; tapkey w4; key b0 up`, `tapkey w8`, `tapkey w12` - steps 1, 5, 9, 13 with 5 accented (par170 4369 = 0x1111, par171 16, par172 100; the page says "Step 5 accented").
- The bars watched are the engine's own bars: `tap PLAY` twice restarts from the top (play_start(1) zeroes sixteenth and en_bars, firmware/src/dsp/amb.c:4564-4571) and the host's `bar N` returns after bar N-1's 16 sixteenths (en_bars is the sixteenths ticked, amb.c:3256), so a `stabwatch` set there covers whole bars. Four bars in Play: Pattern: stabhits 4, 8, 12, 16, stabmask 4369, staboutside 0 - only the lane's own steps fire, chance 100 so all of them.
- Play: Auto again (spin K4 -1, par105 0, the lane's 4369 untouched): restarted, four bars - stabhits 12, staboutside 8, stabmask 4228: the stabs come from the generated bar (en_stab_pat), not from the lane's steps, and fall outside them.
- Then saved: the lane's chance moved to 60 (spin K3 -40, par172 60), stopped, 6 s quiet for the autosave (firmware/src/app/ui.c:6375-6388), store_writes 4, `reboot`: format 38, par170 4369, par171 16, par172 60, par105 0; the page opened again (spin K1 5 "Lane Stab", spin K4 1 "Play Pattern", the same three values) and four bars - staboutside 0, stabhits 12 (chance 60 dropping some of the 16), so the reloaded steps, accents and chance drive the firing. 40514 ms simulated, 566 blits.
- Host-only probes for it (the engine untouched): `stabwatch` (host/amb_host.c:2152) starts a watch, `stab_poll()` (host/amb_host.c:638-665, called each simulated ms at host/amb_host.c:1080) reads the engine's own bar record en_stab_v (a step read once a bar, the bar (en_bars - 1) / 16) against the lane's live steps en_par_now(P_DPAT5); `expect stabhits / stabmask / staboutside / stabpat` (host/amb_host.c:1580-1587).
- Audio rendered: `build/host/amb_host tests/scenarios/stab_lane.amb build/scenarios/stab_lane` -> build/scenarios/stab_lane/stab_lane.wav (40.5 s, 6.4 MB; the `wav stab_lane.wav` line in the scenario; peaks: the four Pattern bars -9.4 dBFS, the Auto bars -9.9, the reloaded run -16.1).
- Full regression after it: ./build.sh succeeded (amb.bin 321396 B, loader ota.bin 6819 B, amb.fwsc 609975 B); tests/run_tests.sh - `scenario-stab_lane` ok (the scenario list is a glob of tests/scenarios/*.amb), and the only reds are the ones recorded above: `amb` (tests/host/amb_test.c:1790), `dub1-set`, `dub1-sets`, `cue-editor`, `make-set`. No new failures, and `tests/host/dub1_sets_test.mjs` was not run down again.

## Browser emulator

The local browser emulator (`web/emu/build.sh` -> `build/emu/`) built and served on WSL (GameWolf, Ubuntu 26.04) with no changes to engine, UI or save code and no script edits - the build ran as written once the toolchain was on PATH.

### Toolchain installed (WSL)

EMULATOR.md's browser-emulator section (written for a Mac) points at Emscripten via emsdk; the Mac only needed a private Python because its system `python3` was 3.6. On this WSL box that problem does not exist, so it was done straight with apt-emscripten not used in favour of emsdk (matching the repo's documented flow):

- WSL already had what the other steps need: Python 3.14.4 (>= emsdk's 3.10 floor), Node 26 via nvm, Pillow 13. So the only thing to install was Emscripten.
- `git clone --depth 1 https://github.com/emscripten-core/emsdk.git ~/emsdk`
- `cd ~/emsdk && ./emsdk install latest && ./emsdk activate latest` - `latest` resolved to **emsdk 7.0.1** (emcc 7.0.1), which pulled its own **node 24.19.0** and the wasm binaries into `~/emsdk` (outside the repo, so nothing to gitignore). No `uv`/private Python and no `EMSDK_PYTHON` needed - emsdk used the system `python3`.
- In each new terminal, before building: `source ~/emsdk/emsdk_env.sh` (puts `emcc` and its node on PATH). Verified: `emcc --version` -> 7.0.1.
- No WASI SDK was needed: the build is Emscripten-only (`emcc ... -sSTANDALONE_WASM`).
- `build/gen/felucca_font.h` already existed from the earlier firmware/host build, so `build.sh`'s font step (`python3 tools/gen_font.py`) was skipped and the Pillow/libraqm/FriBiDi wrapper (`gen_font_noraqm.py`) was never needed.
- No sibling `../fm1-reader` checkout: `build.sh` printed its usual note ("no fm1-reader ... the screen reader says the screen's own text, with no voice of its own") and the emulator still built fine. If the reader's voice is wanted later, set `FM1_READER=/path/to/fm1-reader/web` (it needs `words.js` and `espeak/espeak.wasm`).

### Build

```
source ~/emsdk/emsdk_env.sh                 # emcc 7.0.1 on PATH (per new terminal)
sh web/emu/build.sh                          # -> build/emu/ (build/emu/amb.wasm 482361 B)
```

`build.sh` did `cd` to the repo root itself (`cd "$(dirname "$0")/../.."`), so it runs from anywhere; no path fixes were required. Only two harmless compiler warnings appeared (`-Wunsequenced-volatile` at `firmware/src/app/ui.c:3159` and `host/amb_host.c:560`); they are the same as on the host build and not errors. Outputs written to `build/emu/`: `amb.wasm`, `index.html`, `worklet.js`, `dub1container.js`, `dub1sets.js` (no `reader/` - see the fm1-reader note).

### Serve (keeps running after this session)

Started detached from the output folder, so it survives the terminal closing:

```
cd build/emu
setsid nohup python3 -m http.server 8000 --bind 0.0.0.0 >/tmp/opencode/emu_http.log 2>&1 &
```

Bound to `0.0.0.0` (the default) rather than `127.0.0.1` so WSL's localhost forwarding reaches it from Windows; a plain foreground `python3 -m http.server 8000` from `build/emu` is equivalent. Confirmed serving: `index.html` and `amb.wasm` both HTTP 200. To stop it: `kill <pid>` (the pid is in `ss -ltnp | grep :8000`).

### Open from Windows on GameWolf

WSL forwards localhost, so open in a browser (Chrome or Edge, for Web MIDI):

- http://localhost:8000/  (serves `index.html` at the root)

That page is the FM-1 panel in the browser: click the buttons, turn the knobs, hear it live - the way to try the STAB lane (Pattern page's sixth lane) without a device.

## Haboob look

The first visual rebrand of this DUB-1 fork as HABOOB, a deep dub techno groovebox by DesertWolf. Look only: no engine, behaviour, save-format or file-format changes. The README lineage line, the licence and every credit stay as they are. The firmware identity the installers check stays DUB-1: `ANN_NAME` (`firmware/src/main.c:127`, `host/amb_host.c:380`), the set-protocol HELLO version (`setwire.c:406`), `PROJ_MAGIC` "DUB1", the container magics, USB names/descriptors and everything in `tools/` are untouched.

### What changed

- Name on the FM-1 screen (displayed strings only): the splash name (`ui.c` splash: the struck word, the echo repeats, the version line), the crash and safe-mode screens (`main_fm1.c`: "HABOOB CRASH", "HABOOB SAFE MODE", "STARTING HABOOB..."), and a set-load outcome line ("made by a newer HABOOB"). The boot screen now shows HABOOB with a small DESERTWOLF line under it, in the existing fonts (splash frame 20+ draws DESERTWOLF, frame 22+ the version).
- Palette: the screen's colour macros at `firmware/src/app/ui.c:403-423` were retuned to a dust-storm palette. Every drawn element, tint (`K_*_T`), mix and the animated visuals (ripples, scope, spectrum, tape, lanes, meters) recolour with it; the meter peak/clip reds at `ui.c:3871,3874` and the clip "!" badge at `ui.c:3235` were retuned too. Their behaviour is unchanged.

| macro | role | new colour |
|---|---|---|
| K_BG | background | deep warm brown-black #16110c |
| K_PANEL / K_LINE | panel / rule | dark umber |
| K_TEXT | text | warm sand #e8d9bd |
| K_DIM | dim text | muted khaki |
| K_ACC | accent | DesertWolf gold #c9a96e |
| K_PAD (+_T) | chord, scale | dusty sage |
| K_BELL (+_T) | pings | dusty teal-sage |
| K_BASS (+_T) | bass | ochre |
| K_PULSE (+_T) | kick, drums, warnings | amber |
| K_RIM (+_T) | rim | terracotta |
| K_CLAP (+_T) | clap | mustard |
| K_NOISE | noise | warm sand |
| K_FROST (+_T) | dub hold, errors | rust |

- Browser emulator (`web/emu/index.html`): page title (`Emulator · HABOOB`), the page heading and tagline (HABOOB, deep dub techno ... by DesertWolf), the nav label, the meta description and the on-page status/CPU/load messages now read HABOOB. The install, sets and manual pages and their installers keep their DUB-1 identity.

### Screenshots (written by build/host/amb_host; `build/` is not committed)

- Boot screen: `build/scenarios/look-boot/boot.png` (the full splash: HABOOB, DESERTWOLF under it, the version). Also `boot_name.png` (the name struck, mid-echo) and `boot_desertwolf.png` (DESERTWOLF and the version arriving).
- Home page (the Form page, view V_DUB): `build/scenarios/look-pattern/home.png`, and the same page from the other run at `build/scenarios/look-stab/stab_home.png`.
- Pattern page (the Drums button four times, view 16): `build/scenarios/look-pattern/pattern.png` (the kick lane of the drums' five), and `build/scenarios/look-stab/stab_pattern.png` with the Stab lane selected.

Regenerate with:

```
sh host/build_host.sh
build/host/amb_host tests/scenarios/pattern.amb    build/scenarios/look-pattern   # home.png, pattern.png
build/host/amb_host tests/scenarios/stab_lane.amb  build/scenarios/look-stab      # stab_home.png, stab_pattern.png
build/host/amb_host tests/scenarios/look_boot.amb  build/scenarios/look-boot      # boot.png, boot_name.png, boot_desertwolf.png
```

The `shot` lines that capture the home and Pattern pages were added to `pattern.amb` and `stab_lane.amb`, and `tests/scenarios/look_boot.amb` (splash frames + shots, no assertions) was added for the boot screen. No scenario expectation had to be relaxed for the new name or colours: `tests/scenarios/pattern.amb` (→ `build/scenarios/look-pattern`) and `tests/scenarios/stab_lane.amb` (→ `build/scenarios/look-stab`) both pass unchanged, as does the whole scenario set; `./build.sh` succeeds and the package identity is still FM-1_800.

### Pattern spacing and emulator colours (look spacing)

- The earlier "six rows still 17 px apart" note is superseded by `d4420fc`: `draw_pattern` now uses `PAT_Y0 17`, `PAT_ROW 15`, `PAT_LIT 15`, `PAT_HINT 118`, with the selected-lane panel `cv_round(2, y - 1, 236, 15, 4, mix(K_BG, K_PANEL, 10))` and the playhead `cv_round(37 + pos * 12, 16, 11, 90, 2, K_PANEL)` (`firmware/src/app/ui.c:5023-5060`). Regenerated shots: `build/scenarios/look-spacing/stab_pattern.png` and `build/scenarios/look-spacing/pattern.png`; `tests/scenarios/stab_lane.amb` and `tests/scenarios/pattern.amb` pass without changed expectations.
- The browser emulator was restyled in `web/emu/index.html` with CSS variables and SVG overrides only: warm brown page/cards, sand links/nav, DesertWolf gold active/lit/hover states, warm device trays/buttons/keys/knobs/labels; no JS logic, page structure, emulator build flow, or device geometry constants were changed. `source ~/emsdk/emsdk_env.sh && sh web/emu/build.sh` succeeds and writes `build/emu/`.
- Verification: `sh build.sh` succeeds (`amb.bin` 321668 B, loader `ota.bin` 6819 B, `amb.fwsc` 609975 B); the scenario suite has no new reds, only the previously recorded unrelated `amb`, `dub1-set`, `dub1-sets`, `cue-editor`, and `make-set` fixture/tool failures.

### Haboob visuals: the noise specks as drifting sand grains (`d222cba`)

- `draw_specks` (`firmware/src/app/ui.c:3540-3562`) now draws each noise speck as a sand grain blown across the picture: it walks `15..25 px` right and `3..5 px` down over its own life (`700u/500u/350u` by `spk.k`), the spread from a hash of that grain's own `x`, `y` and `t0` so no two move in lockstep; colour is `K_BG` mixed toward a per-grain mix of `K_ACC` (gold) and `K_TEXT` (sand), the bigger grains nearer `K_TEXT` and so brighter (the old `k == 2` half-alpha dimming is gone); the drawn radius is `3` for `k = 2, 1` and `2` minimum (a `5x3` blob), so a grain still reads on the small screen. `specks_take` (`ui.c:3517-3539`), the spawn times and placement, the lifetimes, the age fade and `spk[]` itself are unchanged, and the drift stays inside the picture's existing clip (`cv_clip(0, PIC_Y1)`, `ui.c:5871`): no engine, behaviour or save change, and no new per-pixel loop beyond the one `cv_disc` already does.
- Screenshots (existing scenarios through `build/host/amb_host`; `build/` is not committed): `build/scenarios/look-specks/ripples.png` (`tests/scenarios/screen.amb` - the Form page's ripples with the grains drifting right), `build/scenarios/look-specks/noise.png` (`tests/scenarios/noise.amb` - the Noise page, grains alone, no rings to confuse them), and `build/scenarios/look-pattern/home.png` (`pattern.amb`, the Form page at boot). Regenerate with: `sh host/build_host.sh && build/host/amb_host tests/scenarios/screen.amb build/scenarios/look-specks && build/host/amb_host tests/scenarios/noise.amb build/scenarios/look-specks && build/host/amb_host tests/scenarios/pattern.amb build/scenarios/look-pattern`.
- Checked shot against shot against the previous build on the same scripts: on the Noise page a `7x5` grain sits `+10 px` right and `+2 px` down at the same age, in the `K_ACC`->`K_TEXT` band where the old one was in `K_BG`->`K_NOISE` (54 pixels differ there, every changed blob at least `2x2`); on the ripples shot 34 pixels differ, all inside the picture rows. No expectation had to be relaxed: `tests/scenarios/screen.amb`, `pattern.amb` and `stab_lane.amb` pass as they are, all 50 scenarios pass, and `./build.sh` succeeds with no new warnings (`amb.bin` 321796 B, loader `ota.bin` 6819 B, `amb.fwsc` 609975 B, identity still FM-1_800) with only the previously recorded unrelated `amb`, `dub1-set`, `dub1-sets`, `cue-editor` and `make-set` reds.

### Haboob visuals: the ripple rings as puffs of dust (`c3bfdf3`)

- `draw_ripples` (`firmware/src/app/ui.c:3517-3567`) keeps everything it had - the `rip[]` state, `ripples_take`/`echo_take` spawning, the echo repeat timing (`age - k*ms`, `r = 5.0f + t*RIP_V`), the `a[k] * (1 - r/RIP_R)` alphas, the one smoothing pass per passed repeat and the done/off-after-200 ms rule; only what each visible repeat draws is new (`ui.c:3542-3559`): a burst of sand grains from `dust_puff` (`ui.c:3492-3515`, its places from `dust_hash`, `ui.c:3483-3491`) instead of `wave_ring` rings - `14 - 2*k` grains, never under four, round the repeat's own radius with the specks' `0.44f` squash, `2x2` px, blown right `15..25 px` with `3..5 px` of settle as the repeat ages, the radial scatter growing with k (`3.0 + 2.2k`), each grain's place/keep decision from `dust_hash` of the ripple index, its `t0 & 1023`, `k` and the grain index (never `frand()`: no frame-to-frame flicker), `w[g*RIP_W/n]` setting both which grains a part of the shape keeps and how far out they sit, so the shape still dissolves; the colour is the one already chosen (layer `LC[]`, `K_ACC` for a throw, `K_FROST` frozen) mixed from `K_BG` by the same alpha. A thrown stab's is a plume: half again the grains (`n += n/2`), a wider spread (`1.6x`), brighter gold (`q16(a*2.0f + 0.35f)`) and `3x3` for its `k = 0`. `cv_rect` only, grains capped at 220 a frame (`DUST_MAX`, a budget shared by all ripples and repeats).
- `HABOOB_DUST` (`ui.c:3478`, default 1) is the compile-time switch: `sh host/build_host.sh` builds the dust version; `-DHABOOB_DUST=0` puts the original `wave_ring` rings back for a side-by-side (that build keeps everything else identical).
- Screenshots (existing scenarios through `build/host/amb_host`; `build/` is not committed): `build/scenarios/look-dust/ripples.png` - the Form page's picture with ripples active (`tests/scenarios/screen.amb`, the `shot ripples.png` line it already had), and the same script through a `HABOOB_DUST=0` build at `build/scenarios/look-dust-rings/ripples.png`; the throw's plume at `build/scenarios/look-dust/plume.png` / `.../look-dust-rings/plume.png`, from a scratch script rather than a committed scenario (`listen; wait 3000; tap SEL; key b0 down; wait 1500; key b0 up; wait 120; tap HOME; wait 220; shot plume.png` - a chord thrown on the Arrangement page, the Form page's picture shot while its dust is out). Regenerate with: `sh host/build_host.sh && cc -O2 -ffp-contract=off -std=c99 -Wall -Wextra -Wno-unused-function -Wno-unused-parameter -D_DEFAULT_SOURCE -DEN_HOST -DDUB1_CUES=0 -DHABOOB_DUST=0 -Ifirmware/src -Ifirmware/src/dsp -Ibuild/gen -o build/host/amb_host_rings host/amb_host.c host/stems.c firmware/src/dsp/amb.c -lm && mkdir -p build/scenarios/look-dust build/scenarios/look-dust-rings && build/host/amb_host tests/scenarios/screen.amb build/scenarios/look-dust && build/host/amb_host_rings tests/scenarios/screen.amb build/scenarios/look-dust-rings`.
- Shot against shot on the same script (`screen.amb`): 3083 pixels differ, every one inside the picture's rows (canvas rows 0..85, i.e. above `PIC_Y1`); the picture's lit area there drops from 3227 px of rings to 556 px of grains at the same flatness (`182x77` vs `203x86`), the grains clustering as 69 blobs, 56 of them `1-6` px and radii `1..116` (mean 41, spread 29 - a cloud, not a circle). In the throw shot the rings were 14 connected outlines of `27..1578` px and the puffs are 42 `2x2` grains plus 18 `3x3` (the plume's first repeat). Grains a frame measured through the whole scenario set: at most 183 in any one frame, the busiest scenario averaging 103 - under the 220 cap, which was never reached. Run to run the shots are byte-identical, so the puffs do not flicker.
- No expectation had to be relaxed: all 50 scenarios pass unchanged (`tests/scenarios/screen.amb`, `noise.amb`, `pattern.amb`, `stab_lane.amb` among them), and `./build.sh` succeeds with no warnings at all (`amb.bin` 322132 B, loader `ota.bin` 6819 B, `amb.fwsc` 609975 B, identity still FM-1_800) with only the previously recorded unrelated `amb`, `dub1-set`, `dub1-sets`, `cue-editor` and `make-set` reds.

### Haboob visuals: the haboob's dust wall along the bottom of the picture (`035e5a8`)

- The wall (`firmware/src/app/ui.c:3517-3612`, all of it inside `#if HABOOB_DUST`): a band of blown sand along the bottom of the ripples picture, behind the grains, the puffs, the orbits and the chord's name. Its top edge is `wall_col` (`ui.c:3553-3567`): a lattice of `WALL_LATT 9` px smoothed with smoothstep between hashes of neighbouring cells (`wall_hash`, `ui.c:3541`, `wall_cell`, `ui.c:3545` - floored, so the drift runs back left of nought) with a ragged `WALL_RAG 3` px step over it, the amplitude clamped `0.714 .. 1.00` so the dunes are `10 .. 14` px (`WALL_H 14`); every height comes from a hash of that column's own place - never `frand()`, so the edge never flickers - and the whole lattice drifts right at `WALL_WIND 8` px a second (`sh = now * WALL_WIND / 1000`), as the grains blow. `HABOOB_DUST` (`ui.c:3478`, default 1) is the switch: `-DHABOOB_DUST=0` leaves no wall, no drawing and no cost.
- It breathes with the kick's own duck: the engine's `en_duck` (`0 .. 1`, set once a chunk at `firmware/src/dsp/amb.c:6576`, declared `firmware/src/dsp/amb.h:371`) is read once a frame (`ui.c:3571`) and the breath `br = 1 - WALL_FLOOR(0.70) * min(en_duck, 1)`, so the whole band is `full * (1 - 0.70 * duck)` - `WALL_FLOOR` leaves 30 % at a full duck. Nothing in the engine, its envelope, its depth or its timing is read any other way or changed. Stopped (`!en_playing`) it settles flat at `WALL_SETTLE 3` px with no drift.
- Colour is two flat tones of dusty brown, `mix(K_BG, K_NOISE, step)`: the body `WALL_BODY 3` of the sixteen steps, its lit crest band `WALL_CREST 6` (two px on a dune of five or more, else one), the same tones whether the wall is open or ducked - only its height moves - and both dimmed to `WALL_DIM 7` of those sixteen steps once settled, so the wall never vanishes in a dip and stays under the grains' and puffs' own tones (measured in the ducked shot: body `(49, 44, 32)`, crest `(82, 76, 57)`, against the puffs' `(65, 72, 41)` / `(57, 40, 16)` and the settled wall's `(24, 24, 16)` / `(32, 36, 24)`).
- Columns of the same height merge into runs (`ui.c:3590-3611`): the shallower column rules a run, so nothing is ever drawn over shallower dust, and each run is one body rect down to `PIC_Y1` (the picture's last drawn row, `cv_clip(0, PIC_Y1)`) plus one crest rect over its top - two `cv_rect` per run, `WALL_RUNS 120` of them at most, i.e. 240 rects a frame, never more than one run's width per column. The same walk counts them (`ui.c:3581-3589`, the softest merge tolerance that stays in the budget) and draws them, so the count drawn is the count counted. Measured through all 50 scenarios with a temporary counter (removed again): 59 300 frames drew the wall, at most 17 runs - 34 `cv_rect` - in any one frame, nine runs the typical frame.
- Where it sits and when it redraws: drawn first in the main picture branch, right after `cv_clip(0, PIC_Y1)` (`ui.c:6042-6044`), so the grains, ripples, orbits and the chord's name all lie over it. It is the ripples picture's own layer: `draw_main`'s signature takes the duck in 17 steps and the drift in whole px (`ui.c:6004-6014`), and only for the pages that draw that picture (not the FM / chord-filter / LFO pages, not the scope / spectrum / tape screens; the Pattern, Chords and Desk pages return before it). The wall's bottom is drawing coord 89, i.e. screen row 113, two rows of air above the lanes' own `LN_Y0 94` (row 118). `tests/scenarios/first.amb` blits 1074 with the wall against 1083 through a `HABOOB_DUST=0` build - the wall adds no redraws - and its `first.wav` is byte-for-byte what it was: `a3e3b41f894866cc5e162a75fdaa2099`.
- Host-only probe for it (`host/amb_host.c:666-721`, the engine untouched): `duckshot FILE THRESH` takes a picture as the duck rises through THRESH and `duckflat FILE THRESH` one as it falls back through it (THRESH defaults to 60, `ui.c`-side arithmetic reused by `duck_wall`, `host/amb_host.c:682`, to report the wall's px there), and `expect duck >V` / `<V` / `V` reads the engine's own envelope x100 (`host/amb_host.c:1499`). A shot is a crossing and not a level (it has to come from the other side), and it fires a frame after the crossing: `run_ms` marks the ms the picture really redrew (`ui_fresh`, from `ui.sig[1]` changing, `host/amb_host.c:1126,1134`) and `duck_poll` runs each ms after it (`host/amb_host.c:1142`). The probe arms one shot at a time, so `duckflat` has to come after the `duckshot` has fired.
- Screenshots (from a scratch script rather than a committed scenario, `build/` is not committed): `build/scenarios/look-wall/wall_duck.png`, `wall_open.png` and `wall_stopped.png`, and the same three from a `HABOOB_DUST=0` build in `build/scenarios/look-wall-off/`. The scratch (`/tmp/opencode/scratch_wall.amb`): `duckshot wall_duck.png 80`, `wait 1200`, `duckflat wall_open.png 20`, `wait 3500`, `tap PLAY`, `wait 1500`, `shot wall_stopped.png`, `expect playing 0`. Regenerate with: `sh host/build_host.sh && mkdir -p build/scenarios/look-wall build/scenarios/look-wall-off && build/host/amb_host /tmp/opencode/scratch_wall.amb build/scenarios/look-wall && cc -O2 -ffp-contract=off -std=c99 -Wall -Wextra -Wno-unused-function -Wno-unused-parameter -D_DEFAULT_SOURCE -DEN_HOST -DDUB1_CUES=0 -DHABOOB_DUST=0 -Ifirmware/src -Ifirmware/src/dsp -Ibuild/gen -o build/host/amb_host_nodust host/amb_host.c host/stems.c firmware/src/dsp/amb.c -lm && build/host/amb_host_nodust /tmp/opencode/scratch_wall.amb build/scenarios/look-wall-off`.
- What the shots show, with the probe's own numbers (identical run to run): at 1009 ms `duckshot` fires at duck 86 (deepest 99) with the wall `4 .. 6` px - crest at screen row 110, body rows 111..113, the whole 240 px covered - against `9 .. 13` px at 1729 ms when `duckflat` fires at duck 15 (deepest 97), i.e. the edge swells back over the release; and stopped, a flat settled band in rows 111..113 in the dim tones, `wall_stopped.png` after `tap PLAY` (`expect playing 0`). The `HABOOB_DUST=0` run prints `the wall 0 .. 0 px` for both shots and its rows 108..113 are background `(16, 16, 8)` with only the puffs in them.
- No expectation had to be relaxed and no scenario changed: `tests/run_tests.sh` ends as it did before this change - the same 68 `ok` and only the previously recorded unrelated `amb`, `dub1-set`, `dub1-sets`, `cue-editor` and `make-set` reds - and `sh build.sh` succeeds with no warnings at all (`amb.bin` 323140 B against 322132 B before, loader `ota.bin` 6819 B, `amb.fwsc` 609975 B, identity still FM-1_800).
- Superseded by the heat shimmer section below: `WALL_RUNS 120` and the "at most 17 runs in 59 300 frames" budget (the runs are banded by row offset now, over `WALL_RECTS 240` rects), the wall's line ranges (`ui.c:3517-3612` is now `ui.c:3587-3699`, its call is `ui.c:6142`), and its signature lines (`ui.c:6004-6014` is now `ui.c:6098-6113`). The edge, the breath, the colours, `HABOOB_DUST`, `duckshot`/`duckflat` and `wall_duck.png` / `wall_open.png` / `wall_stopped.png` all stay as recorded.

### Haboob visuals: the heat shimmer over the dust, driven by the plate's own reverb (`6d5d11a` engine, `0b3395a` the look)

- The engine side is one exported value and nothing else (`6d5d11a`): `en_rev` joins the volatile list at `firmware/src/dsp/amb.c:798`, declared `firmware/src/dsp/amb.h:372`. `render_chunk` sums the plate's own output `|0.5*(wl+wr)|` per sample (`rabs`, `amb.c:6285`, `amb.c:6409`), means it over the chunk into `pl_lev` (`amb.c:3284`, `amb.c:6492`), and the control eases `en_rev` to it, clamped `0 .. 1`, over ~0.45 s next to `en_duck` (`amb.c:6582`): a long tail keeps glowing after the strike. Nothing is fed back into the audio path - `tests/scenarios/first.amb`'s `first.wav` is byte-for-byte what it was, `a3e3b41f894866cc5e162a75fdaa2099`, on this build and on the pre-shimmer build.
- The scale is the calibration: `pl_lev * 128.0f` (`amb.c:6582`). Measured with the host probe over a 10 s window of the same pattern (`/tmp/opencode/shim/prof{lo,mid,hi}.amb`, `revwatch` + `revstats` every second, `midi B0 5B <v>` for the Reverb parameter): Reverb 0 gives `reverb 0` throughout; Reverb 64 gives `7 .. 41`; Reverb 127 gives `19 .. 98`, and the clamp is reached for nothing in the tested material. The first cut, `24.0f`, tops out at `5 .. 28` for Reverb 127 and `1 .. 8` for Reverb 64 (the same scripts through a build with that number back in it): under one px of wobble once the size is quantized to whole px, so the shimmer cannot read at all. `blits` on `first.amb` is not a usable invariant - the same binary on the same script varies run to run (1082, 1096 on this build; 1075, 1081 on the pre-shimmer build) - so the redraw checks use the shorter scripts, where it is stable.
- The shimmer (`firmware/src/app/ui.c:3492-3535`, all of it inside `#if HABOOB_DUST`): a row's sideways offset is `sinf(phase + y * SHIM_K) * amp` whole px - `SHIM_K 0.3` radians a row, i.e. a wave about 21 px tall, so the wall bends as it sways and the dust above it waves through it; `SHIM_T 2000u` ms for the wave to creep past (heat, never jitter); `amp` from `shim_amp` (`ui.c:3508-3519`) as `SHIM_AMP (HABOOB_DUST ? 2 : 0)` times `en_rev` and rounded to a whole px - so 0, 1 or 2 px, one reading of the engine a frame (`ui.c:3652` in the wall, `ui.c:3708` in the ripples, `ui.c:6105` in the signature), each of them gated `en_playing ? ... : 0.0f` so the wall, the puffs and the signature all agree that stopped air is still air. Nothing uses `frand()`; a row's phase comes from `now` and its own row alone. `SHIM_AMP` is 0 with `HABOOB_DUST 0`, and that build reports `the shimmer 0 .. 0 px` even at Reverb 127.
- Where it shows and what it costs: `draw_dust_wall` (`ui.c:3646-3699`) precomputes `dxv[h]` for the 14 rows and bands each run by the row offsets it crosses (`bands[h]`, counted before drawing so the count drawn is the count counted), splitting a run into crest/body pieces only where the offsets change and reaching `WALL_EXT 2` px past either screen edge so a shifted row cannot open a gap; `dust_puff` (`ui.c:3536-3564`) takes one offset per grain on its own row. Sweeping the same walk over 200 drift phases and 286 wave phases at 16 breaths (`br` 0.30 .. 1.00) and `amp` 0 / 1 / 2 (`/tmp/opencode/shim/rects.c`, 2 735 200 frames): worst 95 rects at the softest merge tolerance, no frame over the 240 budget at all; dry, 26 rects wide open and 2 ducked flat - which is the old crest/body rect set, in the same tones, since `WALL_BODY` / `WALL_CREST` are now mixed from `K_BG` to `K_NOISE` before `wall_run` sees them (`ui.c:3687-3689`, a bug in the first cut of the banding, which handed the merge loop's step values to it as if they were colours).
- Redraws: the picture's own signature gains `shim_sig(now, amp) << 17` (`ui.c:6109-6111`) - the wave in `SHIM_PH 16` steps of its cycle, a step every 125 ms, landing on the drift's own cadence (`WALL_WIND 8` px/s moves a px every 125 ms), and its size in px above those - and it is 0 when the shimmer is 0, so a plate with its reverb shut costs the picture no redraws it did not already pay. Measured, three runs each, stable: `cmp-lo.amb` (`wav s.wav; wait 200; midi B0 5B 00; wait 2800; shot`) 78 blits on this build and 78 on the pre-shimmer build; `shot-stopped2.amb` (the same playing, then `tap PLAY`, then 3000 ms) 118 blits on both.
- Dry-state invariant, shot against shot at the same 3000 ms: playing with the Reverb parameter shut (`midi B0 5B 00`) this build's picture is pixel-identical to the pre-shimmer build's, 0 of 57 600 px; stopped after playing at Reverb 127 (`reverb 4`, i.e. 0 px of shimmer) likewise 0 px. With the shimmer live, the same scripts at the same moment differ: Reverb 64 against Reverb 0 in 136 px (8 of them in the wall band, screen rows 100..113, the rest in the puff rows 36..94), Reverb 127 against Reverb 0 in 239 px (16 in the wall band), the wall rows shifting +1 or +2 px against the shut run and the `2x2` grains shifting with them.
- Screenshots (scratch scripts `/tmp/opencode/shim/shot-{shut,med,full,stopped}.amb`, `build/` is not committed): `build/scenarios/look-shimmer/shut.png` (`reverb 0`, `the shimmer 0 .. 0 px`), `med.png` (`reverb 36`, fullest 38, `0 .. 1 px`), `full.png` (`reverb 93`, fullest 94, `0 .. 2 px`), `stopped.png`. Regenerate with: `sh host/build_host.sh && mkdir -p build/scenarios/look-shimmer && for k in shut med full; do build/host/amb_host /tmp/opencode/shim/shot-$k.amb build/scenarios/look-shimmer; done && build/host/amb_host /tmp/opencode/shim/shot-stopped2.amb build/scenarios/look-shimmer`.
- Host-only probe for it (`host/amb_host.c:727-775`, polled each ms at `host/amb_host.c:1198`, the engine untouched): `revwatch` opens a window on `en_rev` (`expect rev` the level now, `revmax` the fullest, `revpeakms` when, `revmin` the emptiest, all x100, `host/amb_host.c:1556-1561`), `revstats` prints that window as it stands together with the shimmer's px it would give (`host/amb_host.c:772`), and `revshot FILE [THRESH]` / `revdry FILE [THRESH]` take a picture a frame after the level rises to THRESH (40) / falls back to it (0), armed one at a time on the crossing rather than the level, as `duckshot`/`duckflat` do. `HABOOB_DUST 0` still compiles with the probe: `SHIM_AMP` is 0 there.
- Nothing else moved: `tests/run_tests.sh` still ends with the same 68 `ok` and the same five previously recorded reds (`amb`, `dub1-set`, `dub1-sets`, `cue-editor`, `make-set`), `sh build.sh` adds no new warnings, and `amb.bin` is 323980 B against 323140 B before (loader `ota.bin` 6819 B, `amb.fwsc` 609975 B, identity still FM-1_800).

## Bass lane progress

- Engine side only, on branch `bass-lane` off `haboob-look` (`7908ee5`): P_DPAT6, P_DACC6, P_DCH6 added last in the enum, at 173-175, so every earlier parameter keeps its saved place, and P_NPARAMS is now 176 (firmware/src/dsp/amb.h:191-198); the PARAMS[] rows "Bass steps" and "Bass acc" (each -32768..32767: a sixteen-step mask as int16, default 0) and "Bass chance" (0..100, default 100) at firmware/src/dsp/amb.c:99. EN_NPLANE is 7 (amb.h:34) and DPAT_PARAM / DACC_PARAM / DCH_PARAM hand lane 6 the new three (amb.h:206-208), so dhit() gives lane 6 the drums' chance and accent semantics untouched (amb.c:3135-3144).
- Play: Pattern fires the bass from lane 6's own steps in tick() (amb.c:3208-3223): the bar's pattern is the lane's steps in Pattern and `bar_bass` in Auto, chance and the unaccented step's level by `dhit(6, st, &vel)`, and `bass_hit()` took two more arguments (amb.c:2103-2131) - `acc`, an accented step an octave over the root's note, taking the place of the plan's own octave note there rather than stacking a second octave, and `vel`, folded into `bass.vel` against Density's own `bass_pv`. Auto is untouched: `acc` 0, `vel` 1.0, the pattern still `bar_bass`.
- Checked with a throwaway engine probe (`/tmp/opencode/bass_probe.c`, built against both this commit and its parent, the repo's tests untouched): lane 6 at 0xAA55 with chance 100 fires exactly its own eight steps a bar (0 mismatches over 8 bars x 16 steps), chance 0 leaves the lane silent and an empty lane silent, and the same lane with steps 4 and 11 accented lifts those 16 notes an octave (29 to 41) and leaves the other 48 as they were; the Auto runs are the same in both builds, note-on for note-on (37 and 41 bass note-ons, 29..36), and `tests/scenarios/first.amb` still renders `first.wav` as `a3e3b41f894866cc5e162a75fdaa2099`.
- The eight PIECES recipes now each end `0, 0, 100` - 176 values apiece (firmware/src/dsp/amb.c:139-255) - so an untouched piece upgrades with lane 6 empty and every bass note played. The save side is not this lane's: format 38 (firmware/src/app/app.h:19, `npar_of` at firmware/src/app/project.c:977) writes P_NPARAMS, 176 now against the 173 a 38 blob holds, and `recipe_prints.h` and the web twins are a generation stale - exactly as at afce99f before 1a8553c / fc69a48 - so `pattern.amb`'s `expect store_writes >3` is not yet measurable here.
- Open, for the Pattern page's seventh lane (as 7cd1089 was for lane 5): ui.c's lists are sized EN_NPLANE but hold six entries - LANE_NAME (ui.c:187) and draw_pattern's SH (ui.c:5292) - so its seventh row labels itself with a NULL string and `cv_text` faults reading it (firmware/src/gfx.c:160, `for (; *s; s++)`); on the host `tests/scenarios/pattern.amb` and `tests/scenarios/stab_lane.amb` both segfault (139) once EN_NPLANE is 7, and `lane_steps()`' Auto branch (ui.c:1545) still answers lane 6 with `en_stab_pat`. Left there too: `en_lane[]` is still 6 in the engine's export (amb.h:412, `lanes()` at amb.c:3105-3110 writes 0..5) and lane 6's params are not in apply()'s `lanes()` case (amb.c:4067), as lane 5's are neither. `./build.sh` succeeded: `amb.bin` 324128 B, loader `ota.bin` 6819 B, `amb.fwsc` 609975 B, identity FM-1_800.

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

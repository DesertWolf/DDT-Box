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
- Sections/arrangement: `section_set()` at `amb.c:2732`; section constants such as `SEC_INTRO`, `SEC_MAIN`, `SEC_BREAK`, `SEC_BRIDGE`, `SEC_OUTRO`.
- Stab pattern functions: `stabs_home()` at `amb.c:1847`, `stabs_evolve()` at `amb.c:1855`, `stabs_bar()` at `amb.c:1868`.
- Chord voicing: `voice_chord()` at `amb.c:1366`, `en_chord_tones()` at `amb.c:615`, `en_voicing()` at `amb.c:621`.
- Duck state: `duck_x`, `duck_d`, `duck_depth`, `duck_rel`, `duck_xb`, `duck_db`, `duck_relb` around `amb.c:1284`.
- Duck parameter application: `P_DUCK` case in `apply()` around `amb.c:4083`.
- Duck processing in render/mix: around `amb.c:6342`.
- Swing state: `swing` at `amb.c:1267`; `P_SWING` applied around `amb.c:4021`.
- Echo/delay/reverb storage: `dl_t dl[L_N]` around `amb.c:3262`; `reverb()` around `amb.c:3292`.
- Main render/mix pass: `render_chunk()` around `amb.c:6261`.

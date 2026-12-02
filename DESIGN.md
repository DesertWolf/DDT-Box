# DDT Box design notes

## Context

DDT Box is a DUB-1 fork. The goal is to keep the existing DUB-1 dub engine, sound, FM-1 UI structure, and flash save system, while replacing the generative/self-playing direction with a step sequencer and live performance model.

The main musical priorities are:

- The chord stab plus its echo/delay and reverb behavior should be the lead voice and the main step-sequencer target.
- Kick ducking should become a live control that ducks sub bass and echo/reverb returns.
- Rhythm should stay simple and performable, but humanized through timing, velocity, chance, accent, swing, and per-step variation.
- The fork should not redesign the low-level engine or flash storage first; it should extend the existing engine, UI, project save, and container model.

## Existing base

- Core engine: `firmware/src/dsp/amb.c` and `firmware/src/dsp/amb.h`.
- Existing UI/pages: `firmware/src/app/ui.c`, `firmware/src/app/panel.c`, `firmware/src/app/plat.h`.
- Existing chord/stab voice: `voice_chord()` at `amb.c:1366`, `stab_fire()` at `amb.c:1901`, `render_stabs()` at `amb.c:4978`.
- Existing echo/reverb chain: `echo_time()` at `amb.c:3404`, `echoes()` at `amb.c:3491`, `reverb()` at `amb.c:3292`, called from `render_chunk()` around `amb.c:6261`.
- Existing duck chain: kick sets duck state around `amb.c:3162`, and `render_chunk()` applies ducking around `amb.c:6342` and `amb.c:6399`.
- Existing pattern mode: `P_DMODE`, `P_DPAT0..4`, `P_DACC0..4`, `P_DCH0..4`, and `P_DACCENT`.
- Existing saved project state uses the 1.5.0 WORK frame store in `firmware/src/storage.c`, `firmware/src/app/project.c`, and `firmware/src/app/container.c`.

## Required code changes

- Add a DDT step data model for sequenced lanes, likely extending or superseding the existing DUB pattern arrays for stab, kick, sub bass, hats/percussion, echo/reverb sends, and duck behavior.
- Add stab-step support to the engine: explicit per-step chord/stab gates, velocity, chance, accent, throw amount, echo send, and reverb send.
- Extend `tick()` and `stabs_bar()` behavior so sequenced stab steps can coexist with, and eventually replace, generative `stabs_home()` and `stabs_evolve()` behavior.
- Extend `stab_fire()` so each sequenced stab can receive step-local velocity, throw, echo send, reverb send, and optional chord target.
- Make kick ducking a controllable live routing target: add or expose separate depth/release controls for the main echo/reverb path and the bass bus, using existing `duck_x`, `duck_xb`, `duck_d`, `duck_depth`, `duck_xb`, `duck_db`, and related state.
- Add live humanization controls that operate per lane and per step: swing, timing offset, velocity randomization, chance, accent, and optional phrase-level variation.
- Add UI pages or view modes for step editing and live performance without breaking current DUB-1 pages.
- Extend project saving and container serialization so new DDT step/duck/humanization state is saved, loaded, migrated, and restored through `project_save()`, `project_load()`, WORK frames, and `container.c`.
- Keep flash low-level support unchanged; the current frame-store and UC25HQ80 handling should be reused as-is.
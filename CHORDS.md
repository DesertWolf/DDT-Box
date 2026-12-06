# CHORDS.md - how chords and the generative layers work

Mapping notes for planning a "Hands" mode (fully manual: nothing generative plays, the user's own patterns and chords only) and manual chord control. Read from `main` at `cf5cfbb`. No code changed by this document.

## 1. Chord choice: how the current chord is picked

### The raw material: key, mode, pool

- The scale is a 12-bit note pool, `pool` (`amb.c`), root bit 0. `en_scale()` (`amb.c:610`) turns the pool into a list of semitone steps `steps[]` and returns the step count `nsteps`; it always forces bit 0 (`pool |= 1u`), so the root is always in.
- `P_MODE` picks one of 13 pools from `EN_MODE_POOL[]` (`amb.h:38-42`: Ionian .. Aeolian, the two pentatonics, then KellyOffski's five Japanese scales). The UI's `set_mode()` (`ui.c:1098`) writes `proj.par[P_MODE]`, sets `proj.pool` to that mode's pool and posts both (`en_set(P_MODE)`, `en_pool()`).
- `P_ROOT` is the key, absolute pitch class 0..11, and is the pool's own root note (the pool is relative to it: `pool_set()` at `amb.c:4283` re-scales and re-walks any degree slot the new scale has no room for).
- The 27 panel keys on a normal page toggle pool notes through `toggle_note()` (`ui.c:1080`), i.e. the user can hand-edit the scale but never the root (`rel == 0` refused) and never below 3 notes.
- `scale_set()` (`amb.c:1368`) refreshes `nsteps`/`steps[]` after a pool change.

### Generated chords: degree + voicing shape

There are two ways a chord exists, and `voice_chord()` (`amb.c:1388`) is the single place they meet. It fills the four stab voices `stab[i].note` (all `EN_NPAD` voices of the chord voice take the same note), the exported `en_chord[]`, `en_chord_root`, `en_chord_n`, the bass/ping-facing `chord_pcs[]`, `chord_nt`, and `root_note` (C3..B3, the octave the chord is voiced in), and it sets `en_chord_slot` for the UI.

Generated branch (`chord_slot == -1`):

- `deg` is a scale degree (0 = home), `shape` is the voicing flag.
- `en_chord_tones()` (`amb.c:637`) -> `stack()` (`amb.c:622`): the chord's tones in stacking order - the root, then every other scale step (thirds in a 7-note scale, fourths in a pentatonic), then what is left; capped at 4 for a 6+-note scale, 3 otherwise; distinct pitch classes only. `OFF[7] = {0,2,4,6,1,3,5}` is the stacking order over the scale's steps.
- `en_voicing()` (`amb.c:643`): four intervals above the root. `shape` 0 = the open 7th (root, 5th, 7th, 10th); `shape` 1 = a 9th without its fifth (root, 7th, 10th, 14th). Intervals are sorted ascending, forced apart by octaves. For pools of 5 notes or fewer (the pentatonics and the Japanese scales) it searches octavings within 26 semitones for the voicing nearest this one with no adjacent semitone cluster - a koto spread.
- `shape` comes from the voice: `regrow()` (`amb.c:4313`) sets `shape = cvoice == CV_KEYS || CV_PAD || CV_BELL`, and `walk_shape` with it; a walk slot's own type carries `& 1` (see below).

Written branch (`chord_slot >= 0 && par[P_CQ0 + chord_slot]`):

- The slot's absolute root `r = par[P_CR0 + slot]` plus `en_chord_iv(q, x, iv)` (`amb.c:1461`): kind `q` gives the third and fifth from `THIRD[7] = {3,4,3,2,5,3,4}` and `FIFTH[7] = {7,7,7,7,7,6,8}` (`amb.c:1463`), and the seventh `s` = 9 on Dim else 10; the type `x` chooses the four intervals - triad (open, root doubled), 6, 7, M7, 9, 11, add9 (`EN_CX_*`, `amb.h:507`), with the sus's own note replaced by the fifth an octave up when a type would collide.
- Then `chord_pcs[1..3]` are re-derived in name order (root, third, fifth) from the plain 7th voicing so the bass and the fifths see the chord in name order (`amb.c:1404-1410`).
- The degree is recovered for the pings: `deg = en_deg_of(pool, r - par[P_ROOT])` (`amb.c:1529`) - the nearest scale degree to the written root, lower on a tie. So a written chord still drives the pings, the bass fifths and `bell_note()` (`amb.c:1373`).

### The eight progression slots

`EN_NPROG` is 8 (`amb.h:505`). Three parallel parameter rows, one per slot (`amb.h:83-85`):

- `P_CR0..7` the root: an absolute pitch class 0..11 when a chord is written, else `degree + 1` (1..7) when the slot is the walk's, else 0.
- `P_CQ0..7` the kind, `EN_CQ_*` (`amb.h:506`: Empty, Major, Minor, Sus2, Sus4, Dim, Aug), 0 = none.
- `P_CX0..7` the type `EN_CX_*`, or for a walk slot the voicing shape 0/1.

So a slot is exactly one of three things (`amb.c:1439-1440`):

- written chord: `P_CQ != 0` -> `slot_is_walk()` false, `slot_is_gap()` false.
- walk slot (scale-degree mode): `P_CQ == 0 && P_CR != 0` -> a degree of the scale, so it follows key and mode. Engine side `slot_walk()` (`amb.c:1440`), UI side `slot_is_walk()` (`ui.c:681`).
- gap: both 0 -> `slot_gap()` (`amb.c:1439`) / `slot_is_gap()` (`ui.c:682`): the chord before it held.

`prog_len()` (`amb.c:1441`, UI mirror `prog_count()` at `ui.c:1461`) runs to the last slot that is not a gap - the progression's length for Loop.

`prog_publish()` (`amb.c:1449`) copies the three rows into `en_prog_slot[8][3]` and bumps `en_prog_gen` with `en_prog_q = q_r`; `prog_take()` (`ui.c:1506`) mirrors them back into `proj.par`, so the engine is the owner of the slots and the UI is a mirror. `en_prog_pos` (`amb.c:1436`) tells the UI which slot sounds.

### When the engine uses written slots, and when it generates

`slot_play(k)` (`amb.c:1611`) is the switch:

- `P_CQ0 + k` non-zero: `chord_slot = k`, `voice_chord()` on the written chord.
- else `P_CR0 + k` non-zero: `chord_slot = -1`, `deg = (P_CR0+k - 1) % nsteps`, `shape = P_CX0 + k & 1`, `voice_chord()` generated on that degree - a slot the walk wrote, played exactly as written but still scale-relative.
- gap: neither branch runs, so nothing changes and the previous chord keeps sounding. `chord_bars = 0` in all cases.

`chord_change()` (`amb.c:1625`) is the only thing that calls `slot_play()` on a barline, and it differs by Play mode (`P_PMODE`, bit 2 `EN_PLOOP` = Loop, bits 0-1 the walk character; `PLAY_LOOP` macro at `amb.c:1551`):

- Loop (`PLAY_LOOP`): `prog_pos = (prog_pos + 1) % prog_len()`, `slot_play(prog_pos)`. Nothing is written, nothing generated: the eight slots in turn, to the last non-gap, a gap holding the chord before it. **Loop with all eight slots written is already a fully written progression.**
- Endless: every slot moves up one (`P_CR/P_CQ/P_CX` shifted down by one slot, `amb.c:1638-1642`), then `slot_walk_set(7, walk_from(walk_last))` writes the walk's new chord into slot 8, `prog_pos = 0`, `slot_play(0)`. So Endless always generates one chord per change, into the vacated last slot; the user's written slots travel through the window unchanged and leave at the front.

Generation, not slots, is therefore only unavoidable in Endless (and in these engine entries that write slots directly):

- `walk_fill()` (`amb.c:1597`): a fresh piece whose eight slots are all gaps gets eight walked chords from home. Called from `regrow()` (`amb.c:4320`) for Endless only.
- `pool_set()` (`amb.c:4283`, the re-walk at `amb.c:4290-4301`): a mode/pool/key change re-walks any walk slot the new scale has no room for, lands on a diminished chord, or repeats the slot before.
- `en_prog_rewalk()` -> `C_REWALK` (`amb.c:4800`): ALGORITHM on the Chords/Walk page and EDIT held on ("NEW CHORDS") re-walk every walk slot except the one playing, leaving written slots and gaps alone.
- `C_PROT` = `en_prog_rotate()` (`amb.c:4845`): Loop -> Endless rotates the eight so the slot playing becomes slot 1.
- `walk_from(d)` (`amb.c:1554`): the degree picker - Home most of all (65% / 35% / 15% by character `EN_WALK_*`: Home, Wander, Free), else a weighted draw over the scale's degrees (`W7[3][7]` for heptatonic, flat for pentatonic), never the same degree, never a diminished one (`stack()`'s fifth tested for 6 semitones), no ping-pong back to `walk_prev` (`BACK[3]`). It also flips `walk_shape` now and then when `vary_m` allows (`amb.c:1586`) - the voicing varies with Vary.

`en_walk_chord()` (`amb.c:1489`) is the reverse mapping used by the UI: a walk slot shown as the written chord it would make (kind/type inferred from the stacked third, fifth, seventh), which is what `slot_write()` (`ui.c:695`) commits the moment a key touches it - a walked slot edited becomes a written slot, its kind and type kept.

### Scale-degree mode, in short

Scale-relative slots are the walk's slots: `P_CQ = 0`, `P_CR = degree + 1`, `P_CX = voicing`. They re-voice automatically under a new key, mode or hand-edited pool. Absolute slots are the user's: `P_CQ != 0`, `P_CR = pitch class`, and they do not move when the key moves (their degree is only inferred, for the pings and the bass's fifths).

## 2. Chord timing: when the chord moves, and what stops it

### Naming first, because NOTES.md and the manual mislead here

- `P_DRIFT` is **not** the Form page's Drift. Its PARAMS label is **"Change"** (`amb.c:42`: `{"Change", 0, 6, 4}`), it is the Chords/Walk page's "how long this chord lasts", and its unit is bars.
- The Form page's Drift is `P_MOVE` (`{"Drift", 0, 100, 0}`, `amb.c:96`), the generative amount for the dub mixer's rides and both LFOs. Nothing to do with the chord's timing.
- So "how much the piece moves" is `P_MOVE` + `P_MOTION` + `P_VARY` (+ per-layer trims), while "when the chord changes" is `P_DRIFT` alone.

### The clock

- `tick()` (`amb.c:3152`) is called once per sixteenth; `clock_pulse()` (`amb.c:4583`) drives it from the tempo/swing grid. When `sixteenth & 15 == 0` (`amb.c:3157`) `bar_start()` (`amb.c:2944`) runs, so **every chord change is on a barline** - never mid-bar.
- Counters, `amb.c:1333`: `sixteenth`, `bar` (bars since the piece started), `chord_bars` (bars since the chord last moved). `change_pending` at `amb.c:1365`. `prog_pos` is which slot sounds; `en_prog_pos` (`amb.c:1436`) publishes it to the UI.
- `pb = bar & 7` (`amb.c:2946`) is the bar's place in the eight-bar phrase; `en_phrase_bar` exported (`amb.c:807`).

### The gate: `bar_start()`, `amb.c:3033-3038`

```c
if (!en_frozen && (change_pending || (db && bar > 0 && chord_bars >= (uint32_t)db))) {
    change_pending = 0;
    chord_change();
}
en_drift = db ? fm_clampf((float)chord_bars / (float)db, 0.0f, 1.0f) : 0.0f;
chord_bars++;
```

with `db = en_drift_bars(par[P_DRIFT])` taken at `amb.c:2946`.

- `DRIFT_BARS[7] = {2, 4, 8, 16, 32, 64, 0}` (`amb.c:383`); `en_drift_bars()` (`amb.c:387`) indexes it, so **Change 0..6 = 2, 4, 8, 16, 32, 64 bars, or 6 = Hold**. Out-of-range values fall back to index 6 (Hold). The UI prints `Hold` for 0 bars (`amb.c:493`) and `N bars` otherwise (`amb.c:523`). Default Change is 4 = 32 bars.
- `db == 0` (Hold): the second term is always false, so **nothing ever changes the chord by itself**. The test asserts this, and that `C_NEXT` still moves it while holding (`tests/host/amb_test.c:599-615`).
- `bar > 0`: a piece (or a `regrow()`, see below) starts on the home chord and the first automatic change is a full `db` bars in.
- `en_frozen`: the DUB HOLD freeze (`en_freeze()` `amb.c:769`, `C_FREEZE` at `amb.c:4761`) blocks this gate too - the test at `tests/host/amb_test.c:617-630` checks the chord holds while frozen though Change is at its shortest. Freeze is a pause on the generative clock, not a manual mode.
- `change_pending` is the "on the next bar" request. `en_next()` (`amb.c:768`) posts `C_NEXT`; the handler (`amb.c:4755-4759`) defers it while playing and runs `chord_change()` at once while resting. UI: EDIT held half a second on the Chords page (`NEXT_HOLD 500u`, `ui.c:1459`, calls `en_next()` at `ui.c:1535`); CUE_NEXT (`cues.c:280`). So the only existing "change the chord now" control is *move to the next chord*, always bar-quantised while playing.
- `chord_bars = 0` on every change (`slot_play()` at `amb.c:1622`, the Loop branch at `amb.c:1635`), and on `regrow()` (`amb.c:4340`, with `change_pending = 0` at `amb.c:4341`) - so a new piece, a shake, or `C_REGROW` (`amb.c:4787`) re-times the bar clock from the top.
- `en_drift` (`amb.c:3037`) is the exported 0..1 progress toward the next change, 0 when holding. The UI draws it as the clockwise ring on the Chords page (`ui.c:5823`), as part of the LEDs (`ui.c:6093`, `ui.c:6940`), and as the "next change" blink when `en_phrase_bar == 7 && en_change_next`.

### What one change does: Loop vs Endless (`chord_change()`, `amb.c:1625`)

- Loop (`PLAY_LOOP`, `amb.c:1551`): `prog_pos = (prog_pos + 1) % prog_len()`, `slot_play(prog_pos)` (`amb.c:1627-1634`). A gap does nothing but hold the previous chord, and the length is the last non-gap slot (`prog_len()`, `amb.c:1441`). **Nothing is generated.** Loop + all eight slots written + Change = Hold is already a fully manual, hand-played chord set; Change > 0 turns it into a fixed looping progression.
- Endless (`amb.c:1637-1649`): the eight slots slide up one (`P_CR/P_CQ/P_CX` copied from slot k+1 to k), slot 8 is written by `walk_from(walk_last)` (`slot_walk_set` `amb.c:1590`), `prog_pos = 0`, `prog_publish()`, `slot_play(0)`. **Every change in Endless generates exactly one new chord** into the vacated slot; written slots and gaps travel unchanged. This is the main place a Hands mode must be cut off.
- `apply()` on a slot edit while that slot is playing re-voices instantly (`amb.c:4137-4143`: `if (nsteps && prog_pos >= 0 && (p - P_CR0) % 8 == prog_pos) slot_play(prog_pos);` then `prog_publish()`), so manual edits are heard on the bar they land on, and mid-bar too.
- `apply()`'s `P_PMODE` case (`amb.c:4144-4155`): to Loop, the eight stay as they are and continue from the slot playing; to Endless, `walk_fill()` (`amb.c:1597`) gives fresh walked chords if every slot is a gap. Turning Loop off by knob posts `C_PROT` (`ui.c:953`, handler `amb.c:4845`) so the slot playing becomes slot 1.

### What the chord clock is *not* tied to

- Phrases: `phrase_plan()` (`amb.c:2860`) and `ph_bar()` (`amb.c:2876`) own the drums' and bass's patterns and the kick's shape on the eight-bar phrase; `ph_new_next` (`amb.c:3027`) and `en_change_next` (`amb.c:3031`, bits 1 plan / 2 kick / 4 section) are the UI's warning that the next phrase brings a change. Chord timing ignores all of it: `db` and `bar` only. With Change 8 or 16 a chord change happens to land on a phrase line; with 2, 4, 32 or 64 it does not.
- Sections: `section_pick()` (`amb.c:2807`) and `section_set()` change mix and effects, never the chord. `P_MOTION` 0 stops the arrangement from moving; `lock` (`C_LOCK`, `amb.c:4816`) gates the phrase/kick/hats re-draws (`!lock` at `amb.c:3027`, `amb.c:3042`) - neither one gates `chord_change()`.
- Vary: the chord's own variation is the stab pattern, not the chord. Every two bars, `stabs_evolve()` runs with probability `lay_a[VY_CHORD] * 0.6` (`amb.c:3039-3041`), where `lay_a[]` folds Vary with the layer's trim (`P_CVARY`, `ev_of()` / `lay_a` around `amb.c:1118-1175`); -50 (`Hold`) makes it 0. Hats trade steps at phrase starts under `ev_of(VY_DRUMS)` (`amb.c:3042-3044`). So `P_VARY = 0` or the chord's trim at Hold stops the *pattern* from moving while the chord still changes on Change.
- Throws: `P_CTHROW` (x0..x3, `apply` `amb.c:4161`) and `en_stab_thr` decide when a stab is thrown into the echo, unrelated to chord timing.

### The timing settings that get a chord to hold

| Setting | Where | Effect on chord timing |
|---|---|---|
| Change = Hold (6) | `P_DRIFT`, gate `amb.c:3033` | no automatic change at all; `C_NEXT` still moves it |
| Loop, no gaps | `P_PMODE` bit 2, `chord_change` `amb.c:1627` | no generation; the eight hand-written slots repeat |
| Loop, all eight written | `P_CQ* != 0`, `prog_len()` | a fully written progression, bar-quantised |
| Freeze (DUB HOLD) | `en_frozen`, `amb.c:4761` | the whole generative clock paused, chord included |
| Motion 0 / Vary 0 / trim Hold | `P_MOTION`, `P_VARY`, `P_CVARY` | the chord still changes; its pattern and mix stop moving |
| Change 2..64 | `DRIFT_BARS` | fixed bar period, phase-locked to `bar`, re-timed by `regrow()` |



## 3. The Chords page UI: what the user can already reach

### Naming, because two pages look alike

- `V_CHORD` = **"Chord"** (`ui.c:39`, `VIEW_NAME` `ui.c:54-58`) is the chord *layer's* page (ENV's): KNOB 1..4 = `P_STABS`, `P_CTHROW`, **`P_DRIFT`**, `P_CVARY` (`VIEW_KNOB` `ui.c:208-210`). The Chord page is where Change (the chord's length) sits next to the layer's amount, its throws and its Vary.
- `V_CHORDS` = **"Chords"** (`ui.c:39`) is the *progression slots* page: KNOB 1..4 = `K_SLOT`, `K_CQ`, `K_CX`, `K_PLAY` (`VIEW_KNOB` `ui.c:233`).
- `V_WALK` = **"Walk"** (`ui.c:39`, added 1.4.0) is the Chords page's second: KNOB 1..4 = `K_WALK`, `P_DRIFT`, `K_NONE`, `K_NONE` (`ui.c:260`) - the walk's character and Change again.
- Neither has a page button of its own: `VIEW_BTN[V_CHORDS]` and `[V_WALK]` are `B_NONE` (`ui.c:59-62`). **EDIT is the page button.**

### Getting there, and EDIT's three gestures

- `B_EDIT` is handled on release: `edit_released(plat_ms() - ui.down_t[B_EDIT])` (`ui.c:2438-2439`; the press case at `ui.c:1687`).
- `edit_released()` (`ui.c:1530-1552`):
  - tap from any other page -> `V_CHORDS`, remembering `ui.chords_from`; leaves PERFORM first (`perf_set(0)`, `ui.c:1543-1545`).
  - tap on `V_CHORDS` -> `V_WALK`; tap on `V_WALK` -> back to `V_CHORDS` (`ui.c:1538-1541`).
  - held >= `NEXT_HOLD` (500u, `ui.c:1459`) -> `en_next()`, said as `NEXT CHORD` / `ON THE BAR` (`ui.c:1534-1537`).
  - held on >= `SHAKE_HOLD` (1500u, `ui.c:1923`) with nothing turned meanwhile -> `en_prog_rewalk()`, `NEW CHORDS <Home|Wander|Free>` (`ui.c:2486-2492`, `edit_new` at `ui.c:1529`). Note this is the *same* rewalk ALGORITHM does; the "shake" gesture on other buttons is a different thing.
- So the existing manual chord gestures are exactly: **select a slot, edit its kind/type/root, ask for the next chord on the bar, and re-walk the walk's slots.** Nothing selects a slot *to play*.

### KNOB 1: the cursor, not the playing slot

- `K_SLOT` range 0..`EN_NPROG-1` (`knob_range` `ui.c:810`), label `Slot` (`ui.c:819`). Turning it sets `ui.slot` only and returns: "only where the page looks: nothing saved" (`ui.c:977-979`).
- `ui.slot` is the cursor for K_CQ/K_CX/K_ keys; the slot actually sounding is the engine's `en_prog_pos` (`amb.c:1436`), shown separately. The two are independent.

### KNOB 2 / KNOB 3: kind and type, and what "the walk's" means

- `K_CQ` label `Chord`, `K_CX` label `Type` (`ui.c:819-821`), ranges `EN_NCQ-1` / `EN_NCX-1` (`ui.c:810`), text via `en_param_text(P_CQ0/P_CX0 + ui.slot)` (`ui.c:841-842`).
- Turning either first calls `slot_write(ui.slot)` (`ui.c:980-982`), which converts a walk slot into a written one *as it sounds*: `walk_written()` -> `en_walk_chord()` (engine `amb.c:1489`) gives the root, kind and type the degree and voicing actually produce, and `slot_write()` writes all three (`ui.c:695-703`, `ui.c:689-692`).
- `knob_get(K_CQ / K_CX)` reports `walk_written()`'s numbers while the slot is still the walk's (`ui.c:757-763`), so the knobs show a walked chord as if it were written; the first touch makes that real.
- `K_CQ` to 0 (Empty) clears `P_CR0 + slot` and `P_CX0 + slot` too: the slot becomes a **gap**, the chord before it held (`ui.c:983-986`).
- `slot_is_walk()` / `slot_is_gap()` are the UI mirrors of the engine's `slot_walk()` / `slot_gap()` (`ui.c:681-682` vs `amb.c:1439-1440`).

### KNOB 4: Play

- `K_PLAY` is a 0/1 knob (`ui.c:810`), text `Endless` / `Loop` (`ui.c:881-883`), and turning it keeps the walk's character in bits 0-1 (`ui.c:1005-1007`).
- Turning Loop *off* posts `en_prog_rotate()` in `knob_set()` (`ui.c:951-953`), so the slot playing becomes slot 1 (`C_PROT`, `amb.c:4845`).

### The keys: the slot's root

- On `V_CHORDS`, a key press (not release) goes to `slot_key(i)` and consumes the key (`ui.c:2509-2512`); `ui.perf` first, and REC held swallows the keys entirely (`ui.c:2501-2505`). On other pages the same keys edit the scale instead: `toggle_note((5u + i) % 12u)` (`ui.c:2515-2516`, key 0 is F3, `plat.h`).
- `slot_key()` (`ui.c:1519-1527`): `slot_write(ui.slot)` first ("the walk's: its kind and type kept, the root yours"); a **gap becomes a Minor** before the root is written, because a bare root would read as a walk degree and K_CQ would then overwrite it with that degree's chord; then `knob_set(P_CR0 + ui.slot, (5u + key) % 12u)`.
- All 27 keys map onto the 12 pitch classes (`(5 + i) % 12`), so white and black keys alike are roots. There is no octave control here: the octave is the engine's, `voice_chord()` keeping `root_note` in C3..B3 (`amb.c:1412-1419`).
- The key's note is announced as the slot's name: `say(slot_label(ui.slot, nm), 0)`.

### ALGORITHM: the walk's character, and an instant re-walk

- On `V_CHORDS` or `V_WALK`, ALGORITHM steps `P_PMODE` bits 0-1 through `Home / Wander / Free` and posts `en_prog_rewalk()` at once (`ui.c:2551-2565`), saying `WALK` with `Home: stays near home` / `Wander: roams wider` / `Free: goes anywhere`.
- `K_WALK` (Walk page KNOB 1) does the same, keeping Loop (`ui.c:1008-1011`).
- `C_REWALK` (`amb.c:4800`) rewrites **only the walk's slots**, never the written ones, never the gaps, and not the slot playing.

### The screen: eight slots, then a keyboard

- `draw_slots()` (`ui.c:5420-5445`), called for `V_CHORDS` (`ui.c:6054`):
  - `n = loop ? prog_count() : EN_NPROG` (`ui.c:5422`, `prog_count()` `ui.c:1461-1467`) - in Loop the slots past the last filled one are not part of the progression at all.
  - a 4x2 grid, `x = 12 + (i & 3) * 55`, `y = 30 + (i >> 2) * 46` (`ui.c:5426`).
  - the slot the cursor is on gets an outline in `K_ACC` (`ui.c:5428-5429`); the slot sounding is filled `K_PAD` (`ui.c:5430`, `now = en_playing && i == en_prog_pos && n`); filled slots `K_PANEL`; empty ones outside `n` dimmed.
  - a gap inside the progression prints `(HOLDS)` (`ui.c:5439`); filled slots print their name, **written in white `K_TEXT`, the walk's in teal `K_PAD`** (`ui.c:5437-5440`) - the colour is the only tell that a slot still follows the key and mode.
  - slot numbering `1..8` in the corner (`ui.c:5432-5435`).
- Under the slots, a keyboard strip C3..G5: 19 white keys from `WK[7] = {0, 2, 4, 5, 7, 9, 11}` at `X0 15, Y0 116`, white 11x24, black 7x14 (`ui.c:5442-5460`). The notes lit are the **cursor slot's**, as the stabs would voice them - `slot_notes()` (`ui.c:1484-1504`) takes the four notes from kind/type or from the degree plus `en_voicing()`, and for a gap walks back to the slot it holds (`*held`), drawn dimmer (`ui.c:5458-5459`), with the root marked.
- `slot_label()` (`ui.c:1468-1480`): a written slot is named by `en_chord_label(root, kind, type)`; a walk slot is named by `en_chord_name()` over the actual voiced pitch classes (`en_chord_tones` + `en_voicing`), so a walked chord's name comes from what it really sounds like, not from the kind/type `en_walk_chord()` infers for the knobs.
- The Walk page draws `draw_walk()` (`ui.c:5813`, blit `ui.c:6072-6092`): the **circle of fifths** with the 12 notes named round it, the current key bright, a dot for each note in the scale (`inkey[]` from `en_scale`), the eight slots' path drawn on the circle, an arrow from the previous root to the new one (`wk_root_seen()` `ui.c:5806-5811`), and, when not frozen and Change is not Hold, `en_drift * 96` dots creeping clockwise from the top showing how far the next change is (`ui.c:5822-5827`).
- LEDs follow the same two facts: both pages light the chord-related LEDs (`ui.c:6413`, `ui.c:6872`), and the panel keyboard lights the cursor slot's root (`ui.c:6664-6666`).

### Who owns the eight slots

The engine owns them; the UI mirrors them.

- Out: `knob_set()` writes `proj.par` and posts `en_set()` (`ui.c:949-951`), so a slot edit travels `C_SET` -> `apply()` (`amb.c:4137-4143`) and, if it is the slot playing, `slot_play(prog_pos)` makes it audible at once; `prog_publish()` then re-exports (`amb.c:1449`).
- In: `prog_take()` (`ui.c:1506-1517`) copies `en_prog_slot[i][0..2]` into `proj.par` whenever `en_prog_gen` moves (Endless sliding, `C_REWALK`, `pool_set`'s re-walk), guarded by `en_prog_q` so a piece's own write is not thrown away mid-handshake. `ui.prog_gen` holds the last generation seen.
- Consequence for a Hands mode: a manual chord must be posted *through* this queue (there is no direct write path that the UI can use), and every engine-side change to the slots will overwrite the UI's copy.


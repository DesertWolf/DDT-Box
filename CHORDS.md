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


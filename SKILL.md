---
name: tas-record-search
description: Find and beat retro console tool-assisted speedrun (TAS) world records with a headless frame-exact emulator, microsecond fixed-address snapshots, macro-move beam search, parallel stage joining, and official emulator replay verification. Use when optimizing a TAS movie, building a fast snapshot-capable emulator search engine, designing RAM-based progress heuristics for action/platform/beat-em-up games, or verifying a TAS run frame-for-frame against the official emulator.
---

# Beat Retro TAS World Records with Exact State Search

This skill turns a retro console emulator into a high-speed search engine that finds faster button sequences than existing tool-assisted speedruns, then proves the finished movie plays back identically in the official emulator.

The method extends [Mikola Lysenko's ratnes](https://github.com/mikolalysenko/ratnes) from single-button NES breadth-first search to full SNES action games using macro-move beam search, slot-despawn heuristics, and parallel stage joining. It beat the 2005 SNES *Teenage Mutant Ninja Turtles IV: Turtles in Time* TAS record (68,100 frames / 18:55.00) by 3,883 frames (64,217 frames / 17:50.28), verified with 0 differing frames in official Snes9x 1.43 rerecording v18.1.

## Rules before you start

- **Never put ROMs, saved states, traces, or rendered videos in Git.** Store them in a local cache (for example `~/.cache/tas-record-search`). Commit only source code, docs, and finished button-input movie files (`.smv`, `.fm2`, `.bk2`).
- **A search frame count is never proof.** A result counts only after the trimmed movie plays to completion in the official rerecording emulator with 0 differing RAM frames against the headless engine.
- **Respect TASVideos AI policy.** TASVideos refuses movies containing AI-generated input. Never submit these runs there. Label every result clearly as an unofficial AI-assisted TAS, and credit every human TAS author whose movie you used as a starting baseline or reference.

## End-to-end workflow

Follow these seven phases in order. Do not skip parity or snapshot self-tests; a 1-frame desync makes hours of search useless.

### 1. Pick a target and lock down the exact emulator

1. Fetch the current published record movie (`.smv`, `.fm2`, `.bk2`) and confirm your ROM checksum matches the exact ROM revision listed for the record.
2. Build the **exact emulator version and CPU core** used by the record as a headless library or binary without GUI/audio output overhead.
   - Watch for subtle core mismatches. On Snes9x 1.43, the C CPU core loses 1 frame during stage 1 music load compared to the official Windows rerecording build (`v18.1`). Using the 32-bit x86 assembly CPU core (compiled with `-mno-sse -mstackrealign` because the assembly calls C with an unaligned stack) matches all 68,086 frames identically.
3. Disable headless DSP/video rendering work that does not affect RAM timing, then replay the full baseline record movie and dump key RAM addresses on every frame.
4. Confirm **0 frames differ** across the entire baseline record between your headless build and the official emulator before writing any search code.

### 2. Build microsecond fixed-address snapshots

Standard emulator save states serialize, compress, and allocate memory on every call. For beam search across millions of trials, copy raw live state directly into flat byte buffers:

1. Disable ASLR and pin heap layout (`personality(ADDR_NO_RANDOMIZE)`, `mallopt(M_MMAP_MAX, 0)`, align initial heap to a fixed base address) so internal pointers inside emulator structs remain valid across runs and binaries.
2. Collect only the minimal live memory spans (CPU/APU/PPU registers, DMA/HDMA tables, Work RAM, APU RAM, open bus, memory-map registers), sort and coalesce overlapping spans, and implement `save(out)` / `restore(in)` as a tight `memcpy` loop.
   - On Snes9x 1.43 this shrinks snapshot size from ~545 KB to **205 KB**, saving and restoring in microseconds.
3. Run a **snapshot self-test** (`selftest`) across dozens of points throughout the game with random inputs: save, step N frames, restore, step N frames again, and assert RAM matches byte-for-byte. Fix any uncaptured global or scratch variable immediately.

See [references/emulator-and-verification.md](references/emulator-and-verification.md) for the snapshot and parity checklist.

### 3. Map RAM and design a monotonic progress score

Search quality lives or dies on the heuristic. Inspect RAM during record playback to locate:
- Scene/level ID, sub-part/wave pointer, camera X/Y, player X/Y/pose/facing/HP/lives.
- Enemy table slots (type, HP, X/Y, pose/state, stun timer, active/alive count).
- Any end-of-stage bonus/countdown counters (for example, surfing points that cost 2 frames each at the end of a level).

**Critical scoring rules learned from real failures:**

1. **Score remaining work, never cumulative kills or score.** Rewarding kills makes the AI stop and farm enemies instead of advancing the camera.
2. **Every forward milestone must raise the score.** If spawning a boss adds a penalty for the boss's HP that outweighs the spawn bonus, the AI will stall at the screen edge and refuse to trigger the boss. Ensure `new_enemy_bonus > enemy_hp_cost + slot_cost`.
3. **Count slot-freeing / despawn time, not just HP.** In beat-em-ups and action games with an active-enemy cap (e.g., 3-4 slots), a dead enemy's body still blocks the next wave until it finishes blinking out. Measure the exact frames each death animation holds a slot (e.g., 84 frames for normal KO vs ~40 frames for a screen throw) and penalize remaining slot-busy frames.
4. **Filter entity types strictly.** Missiles, projectiles, and hazards often have HP in the same enemy table. Counting missile HP as boss damage produces fake speedups that stall on the real boss.
5. **Do not reward extra lives earned from kills.** Only penalize losing a life below the starting count; otherwise kill-heavy slower lines outrank faster lines in boss fights.
6. **Track monotonic maxima for noisy values.** Screen shake during boss fights makes raw camera X oscillate; track `max(past.camera, current_camera)`.
7. **Encode end-of-fight positioning.** If the game auto-walks the player to a victory spot after a boss dies, reward moving toward that spot while the boss is still in its death animation.

### 4. Search over whole moves, not single frames

In action games with multi-frame inputs (double-tap dashes, throws, jump-kicks, specials), uniform single-button beam search cannot chain moves efficiently and usually only ties existing records.

1. **Define a parameterized macro-move grammar.** Pack move type (wait, hit, special, dash, dash-hit, dash-jump, dive-kick, walk, throw, slant-throw, jump) plus fine timing offsets (pre-idle, hold length, follow-up delay) into a compact 16-bit move code.
2. **Step until actionable.** Execute the move, then advance until the player returns to a listening pose (standing, attack recovery, dashing, or mid-air for boss aerials).
3. **Always keep one baseline-follower line (`FOLLOW`).** One branch replays the best known human/previous movie verbatim, guaranteeing the search can never finish behind its starting baseline.
4. **Use niche-diversity beam selection (`choose`).** Do not keep only the top-K raw scores; they collapse into one local optimum. Partition states into score bands and bucket by `(score_band, player_pose, foe_pose, quantized_dx, quantized_dy, stun, facing, x_bucket)`, capping each niche so diverse setups survive.
5. **Check the `.lines` history, not just the first finisher.** A search often stops on the first line that clears a part while an earlier-finishing line sits in the saved line history. Inspect and extract the earliest valid clear.

### 5. Split stages in parallel and join with drift repair

1. Measure whether scenes behave deterministically when entered at different global frames.
2. Solve independent stages (or sub-parts) in parallel across worker processes and machines using fixed-time rounds with checkpoints so runs resume cleanly.
3. Join solved parts into one continuous movie (`join`). When an earlier speedup shifts global frame parity or CPU load and causes a later stage to drift:
   - First test 1-8 idle frames before the drifted stage (an odd frame shift flips alternating attacks/RNG parity in many retro games).
   - If idle alignment does not restore sync (for example, RNG-heavy late stages or cannonball patterns), re-solve that stage directly from the joined state.

### 6. Trim and verify in the official emulator

1. **Trim trailing input.** Measure the exact last input frame needed to reach the ending/victory state, using the same criterion on both the baseline record and the new movie.
2. **Run official emulator verification.** Replay the `.smv`/`.fm2`/`.bk2` in the official Windows/native rerecording emulator (under Wine + Xvfb on Linux) with a Lua script dumping RAM on every frame.
3. **Compare traces frame-by-frame.** Require **0 differing frames** from frame 1 through the victory frame. If even 1 frame differs, debug the desync before claiming any record.

### 7. Render a side-by-side proof video

1. Render raw frames and PCM audio directly from both the old record and the new run in lockstep.
2. Composite old (left) vs new (right) with integer nearest-neighbor pixel upscaling and live frame-accurate clocks that freeze on each run's exact last-input time.
3. Trim pre-gameplay blank screens and logos so frame 1 starts directly on active gameplay.

## References

- [references/tmnt-tech-and-stats.md](references/tmnt-tech-and-stats.md): Complete TMNT IV: Turtles in Time case study, stage splits, discovered game/search tech, and failure modes.
- [references/emulator-and-verification.md](references/emulator-and-verification.md): Headless emulator build, 205 KB fixed-address snapshot layout, self-test, and official Wine+Lua verification setup.

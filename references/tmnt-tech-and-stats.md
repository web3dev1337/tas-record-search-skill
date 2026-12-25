# TMNT IV: Turtles in Time: Tech, Stats, and Failure Modes

Reference notes from beating the October 2005 SNES TAS record (1 player, Raphael, Hard, US ROM).

## Headline stats

| Metric | 2005 Record (nitsuja) | New AI TAS | Delta |
|---|---:|---:|---:|
| Last input frame | 68,100 | 64,217 | **-3,883 frames** |
| TASVideos time (60 fps) | 18:55.00 | 17:50.28 | **-64.72 seconds** |
| Scene 10 cleared frame | 68,856 | 64,910 | -3,946 frames |
| Official Snes9x 1.43 v18.1 diff | 0 / 68,086 frames | 0 / 65,299 frames | Exact sync |
| Snapshot size |: | 205 KB (from 545 KB) | Microsecond restore |
| Search throughput |: | ~80x realtime (~100M moves) | Multi-worker parallel |

## Stage-by-stage breakdown

| Cleared | New run | 2005 Record | Ahead (frames) | Origin |
|---|---:|---:|---:|---|
| Scene 1 | 4,995 | 6,444 | 1,449 | McHazard 2017 baseline (AI solo was +490 over 2005) |
| Scene 2 | 9,998 | 12,190 | 2,192 | McHazard 2017 baseline + AI search |
| Scene 3 | 17,343 | 19,575 | 2,232 | AI search from nitsuja (surfing countdown optimization) |
| Scene 4 | 27,621 | 29,897 | 2,276 | AI search from nitsuja (Shredder fight still favors 2005) |
| Scene 5 | 34,749 | 37,749 | 3,000 | AI search from nitsuja |
| Scene 6 | 40,764 | 44,106 | 3,342 | AI search from nitsuja (random cannonballs after frame 1961) |
| Scene 7 | 46,159 | 49,701 | 3,542 | AI search from nitsuja (+29f from boss-death victory walk) |
| Scene 8 | 54,880 | 58,422 | 3,542 | Same play as nitsuja 2005 (Krang boss tie) |
| Scene 9 | 62,360 | 66,433 | 4,073 | AI search solved in joined run (RNG fights) |
| Scene 10 | 64,910 | 68,856 | 3,946 | AI search solved in joined run (Start-mash enters 4f early) |
| Last input | 64,217 | 68,100 | 3,883 | Trimmed identically on both movies |

## Key RAM addresses (SNES Work RAM `$7E0000`)

| Address | Meaning |
|---|---|
| `0x0082` | Scene index (0..9, 10 = finished) |
| `0x0408` / `0x0412` | Player X / Y |
| `0x0416` | Player pose (listening poses: `0x01`, `0x05`, `0x0c`, `0x13`; airborne: `0x02`, `0x0e`) |
| `0x0438` | Player facing |
| `0x044a` | Player HP |
| `0x1820` | Camera X (shakes in Krang fight; track monotonic max) |
| `0x19c4` | Part / phase counter (changes on wave/scene end) |
| `0x19c6` | Next wave / boss load state (`>= 2` during fade/load) |
| `0x19c8` | Enemy spawn-list pointer (true wave progress) |
| `0x19da` | Enemies alive count |
| `0x1a9c` | BCD kill count |
| `0x1aa0` | Player lives |
| `0x0400 + (k + 4) * 0x70` | Enemy table entries (`k = 0..19`): `+0x14` kind, `+0x16` pose, `+0x4a` HP, `+0x5a` stun, `+0x5c` active flags |

## New tech that unlocked the 65-second gain

1. **Enemy-slot despawn heuristic (`slotTime`):**
   - Active enemies are capped at 3-4 slots. Waves only progress when a slot frees up.
   - Measured slot-block durations by pose:
     - Thrown at the screen (`pose 0x58`): ~25-40 frames total until free
     - Body slam: 50-70 frames
     - Normal KO lying and blinking (`pose 0x4b` -> `0x53`): **84-85 frames**
     - Knocked down with HP left (e.g., 2 HP): `105 + down` frames because the enemy gets back up and must be hit again (a single 2-HP knock-off once cost 146 frames)
   - Penalizing remaining slot-busy frames taught the beam search to prioritize screen throws and clean KOs that free spawn slots twice as fast.

2. **Boss-death victory walk:**
   - Before the end-of-stage victory pose starts, the game walks the turtle to `x = 122..134` at 1 pixel per frame.
   - Adding a center-distance term whenever a boss is at 0 HP (`isBoss && !health`) makes the turtle walk to `x = 128` during the boss's fall animation, saving 29 frames in Scene 7 alone.

3. **Macro-move beam search with mid-air branching:**
   - Single-button search (`beam.cpp`) only tied nitsuja because holding buttons for 3-frame steps rarely discovers tight double-tap dashes, slant throws, or dive kicks.
   - `moves.cpp` packs 15 move families (`WAIT`, `HIT`, `SPECIAL`, `UPDOWN`, `SLANT`, `RUN`, `RUNHIT`, `RUNSPECIAL`, `RUNJUMP`, `RUNKICK`, `WALK`, `THROW`, `SLANTTHROW`, `KICK`, `JUMP`) with randomized fine timing into a 16-bit code, and ends jump moves early in mid-air so boss fights can steer and attack airborne.

4. **Shredder fight room management (Scene 4):**
   - Scene 4 Shredder only takes damage (10 HP) from Foot Soldiers thrown at the screen.
   - Treating enemies as "remaining work" made the AI clear the room and sit empty for a minute. Flipping the Shredder heuristic to reward keeping throwable soldiers alive and in grab range fixed the fight.

5. **Surfing score penalty (Scene 3):**
   - Scene 3 ends with a bonus countdown at `camera = 4000` that costs 2 frames per point (Scene 8 does not wait). Subtracting surfing points from the score saved ~170 frames.

## Real failure modes hit during development (and fixes)

| Failure mode | What happened | Fix |
|---|---|---|
| Kill farming | Scoring kills/damage made slow lines that fought extra enemies beat fast lines that moved on | Score only remaining work (spawn pointer, remaining HP, busy slots) |
| Boss avoidance | Boss spawn bonus (200) was smaller than boss HP + slot penalty, so the AI stood still to delay bosses | Make spawn progress worth more than enemy HP + slot cost; bosses take 0 slot cost |
| Missile HP mirage | Scene 8 Krang looked 260 frames faster because the search counted damage to his missiles | Filter boss HP strictly by boss kind IDs (`isBoss`) |
| Extra-life bias | +150 score per life rewarded kill-heavy slow lines that earned a 1-UP | Cap life bonus at starting lives (`min(lives, option["lives"])`) so only lost lives penalize |
| C CPU core desync | Snes9x 1.43 C core lost 1 frame in Scene 1 music load | Build 32-bit x86 assembly CPU core with `-mno-sse -mstackrealign` |
| Parity drift on join | Shifting a scene's start frame by an odd count flipped an alternating turtle attack | Insert 1-N idle frames on join; re-solve RNG scenes (6 tail, 9, 10) directly in the joined run |

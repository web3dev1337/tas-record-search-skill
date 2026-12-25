# tas-record-search-skill

An AI agent skill and technical playbook for finding and beating retro console tool-assisted speedrun (TAS) world records using exact headless emulation, microsecond fixed-address snapshots, macro-move beam search, and frame-by-frame official emulator verification.

Built from the project that beat the 2005 *Teenage Mutant Ninja Turtles IV: Turtles in Time* (SNES) TAS record by **3,883 frames (64.7 seconds)**.

## Install as a skill

Clone into your agent's skills directory (Claude Code, Antigravity, Codex):

```bash
git clone https://github.com/web3dev1337/tas-record-search-skill ~/.claude/skills/tas-record-search
```

Then ask your agent to use the `tas-record-search` skill on a retro game + baseline TAS movie.

## Case study: TMNT IV: Turtles in Time (SNES, US)

- **Category:** 1 player, Raphael, Hard, power-on to last input
- **Old 2005 record (nitsuja):** 68,100 frames (`18:55.00`)
- **New AI TAS run:** 64,217 frames (`17:50.28`)
- **Gain:** **3,883 frames faster (~64.7 seconds)**
- **Verification:** Replayed to completion in official Windows Snes9x 1.43 rerecording `v18.1` via Lua trace: **65,299 frames compared, 0 differ** (scene counter reaches 10 on frame 64,910 in both).
- **Status:** Unofficial (TASVideos does not accept runs with AI-generated input).

### Stage-by-stage splits

| Cleared | New run | 2005 Record | Ahead (frames) |
|---|---:|---:|---:|
| Scene 1 | 4,995 | 6,444 | 1,449 |
| Scene 2 | 9,998 | 12,190 | 2,192 |
| Scene 3 | 17,343 | 19,575 | 2,232 |
| Scene 4 | 27,621 | 29,897 | 2,276 |
| Scene 5 | 34,749 | 37,749 | 3,000 |
| Scene 6 | 40,764 | 44,106 | 3,342 |
| Scene 7 | 46,159 | 49,701 | 3,542 |
| Scene 8 | 54,880 | 58,422 | 3,542 |
| Scene 9 | 62,360 | 66,433 | 4,073 |
| Scene 10 | 64,910 | 68,856 | 3,946 |
| Last input | **64,217** | **68,100** | **3,883** |

## What new tech made it faster

### 1. In-game TMNT routing and micro-tech
- **Enemy-slot despawn scoring (screen throws vs KOs):** The game caps active enemies at 3-4 slots. A knocked-out Foot Soldier holds a slot for **84 frames** (~1.4 s) while blinking on the floor, versus **~40 frames** when thrown at the screen (and 50-70 for a body slam). Scoring remaining slot-busy frames pushed the AI to clear slots via screen throws so the next wave spawns earlier.
- **Boss-death victory walk:** After a boss dies, the turtle auto-walks to screen center (`x = 122..134`) at 1 pixel/frame before the victory pose triggers. The search walks Raphael to center *while the boss is still falling*, saving 29 frames on Scene 7 alone.
- **Mid-air steering & aerial boss chaining:** Ending selected jump moves airborne lets the search steer and strike mid-air during boss fights instead of waiting to land.
- **Load-frame movement & intermission skips:** Start-mashing skips 383-frame title cards and holding Right during loads grabs free opening steps.

### 2. Emulator and search tech
- **~80x realtime headless Snes9x 1.43 (x86 asm core):** Built without GUI/audio overhead while keeping the 32-bit assembly CPU core of the Windows build (the C core drops 1 frame during Scene 1 music load).
- **205 KB fixed-address snapshots:** ASLR disabled + heap pinned to `0x8a00000` + minimal coalesced live memory spans (shrunk from 545 KB to 205 KB) for microsecond `memcpy` save/restore.
- **Parameterized macro-move beam search:** Single-button beam search only tied the 2005 record. Searching 16-bit packed whole moves (dashes, dive kicks, throws, slant throws, specials) with fine timing, niche-diversity bucketing, and an always-follow-baseline line cracked the record across ~100 million simulated moves.
- **Parallel stage solving & parity-aware joining:** Deterministic stages run in parallel across machines, then join with idle-frame parity alignment or in-context re-solving for RNG stages (Scenes 9 and 10).
- **Automated official emulator verification:** Replays the `.smv` inside official Windows Snes9x 1.43 `v18.1` (Wine + Xvfb + Lua RAM trace) and asserts 0 frames differ.

## Credits and attribution

- **2005 record:** nitsuja ([TASVideos 419M](https://tasvideos.org/419M)): baseline for Scenes 3-10. Scene 8 stays identical to nitsuja's play, and nitsuja's Shredder fight is still faster.
- **Unfinished 2017 run:** McHazard ([TASVideos user file 36046098526977841](https://tasvideos.org/UserFiles/Info/36046098526977841)): baseline for Scenes 1 and 2; all of Scene 1's gain and most of Scene 2's come from McHazard's play (the AI starting from scratch on Scene 1 was 490 frames ahead of 2005).
- **Method inspiration:** Mikola Lysenko's [ratnes](https://github.com/mikolalysenko/ratnes).
- **Emulator:** [TASEmulators/snes9x-rr](https://github.com/TASEmulators/snes9x-rr) (`snes9x-143` branch).

## Files

- `SKILL.md`: Agent skill instructions (7-phase method).
- `references/tmnt-tech-and-stats.md`: Full TMNT tech breakdown, RAM map, splits, and real search failure modes.
- `references/emulator-and-verification.md`: Snapshot engine, self-test, and official replay proof guide.
- `LICENSE`: MIT.

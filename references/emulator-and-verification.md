# Headless Emulator, Fast Snapshots, and Official Verification

## 1. Exact headless emulator parity

1. Pin the exact emulator release and branch used by the published TAS record (for SNES Snes9x 1.43 movies: `TASEmulators/snes9x-rr`, branch `snes9x-143`, matching official Windows `v18.1`).
2. Strip GUI/windowing and skip audio sample synthesis when it does not affect APU/CPU cycle timing (on Snes9x 1.43, zero `so.playback_rate` *after* `S9xInitSound` so the headless DSP skip runs without changing APU timing).
3. Verify the exact CPU core. If the Windows release uses an assembly CPU core, build that same assembly core (32-bit x86 with `-mno-sse -mstackrealign` on Linux).
4. Replay the entire baseline record movie and compare RAM traces frame-for-frame against the official emulator. Require **0 frames differ** before starting any search.

## 2. Microsecond fixed-address snapshots

To save and restore console state in microseconds:

1. **Freeze process address layout at startup:**
   - Call `mallopt(M_MMAP_MAX, 0)` so allocations stay on the contiguous heap.
   - Check `personality(0xffffffff) & ADDR_NO_RANDOMIZE`; if ASLR is on, enable `ADDR_NO_RANDOMIZE` and `execv("/proc/self/exe", argv)`.
   - Align the heap up to a fixed target address (e.g., `0x8a00000`) before calling the emulator's ROM loader, and assert `Memory.RAM` lands at the exact expected pointer.
2. **Capture only live state spans:**
   - Enumerate every struct/array the emulator mutates during execution (`CPU`, `ICPU`, `Registers`, `APU`, `IAPU`, `APURegisters`, `PPU`, `IPPU`, `DMA`, `HDMA` pointers, `OpenBus`, `GetBank`, `FillRAM` IO windows, `Memory.RAM`, `IAPU.RAM`).
   - Sort spans by address and merge overlapping/adjacent intervals.
   - `save(buf)` and `restore(buf)` become plain `memcpy` loops over ~205 KB.
3. **Cache warm-start states safely:**
   - Key on-disk state files by `(frame, hash(movie_prefix, snapshot_size, binary_layout))` so changing emulator struct layouts automatically invalidates stale state files.
4. **Run a randomized self-test:**
   - Play through the game, snapshot ~100 diverse frames (menus, loads, active fights, bosses), step forward with random inputs, restore, replay the exact same random inputs, and verify identical RAM on 100% of checkpoints.

## 3. Official emulator frame-by-frame proof

Never trust the search binary's own frame counter as final proof.

1. Run the official Windows rerecording emulator in Wine on a private `Xvfb` display (`DISPLAY=:97`), scripted via X11/XTest or CLI movie playback.
2. Attach a Lua script that enables `speedmode("maximum")` and logs key RAM words (scene, HP, camera, spawn pointer, kills, player state) on every frame via `registerafter`.
3. Dump the identical RAM words from your headless `trace` binary for the same `.smv` movie.
4. Compare both trace files across every frame up to completion (`compare.py`). Require **0 differing frames** and confirm the game's completion state triggers on the exact expected frame.
5. Trim both the baseline record and the new run with the exact same `trim` criterion (last input frame required to still reach the ending) so the reported delta is strictly apples-to-apples.

# J-Stars Victory VS+ — Native 60 FPS Patch (RPCS3)

A work-in-progress PowerPC assembly patch for **J-Stars Victory VS+** (`BLUS31519` — Version `01.00`) on **RPCS3** that unlocks native 60 FPS gameplay while decoupling menus, battle HUD elements, skeletal animations, hitboxes, and projectile lifetimes to maintain accurate 30Hz logic speeds.

* **Patch Name:** `60 FPS`
* **Game Title:** J-Stars Victory VS+
* **Title ID / Version:** `BLUS31519` (`01.00`)
* **PPU Executable Hash:** `PPU-db1e09abb1a2785532b89e9a366d2510ba8e070c`
* **Patch Version:** `1.00`
* **Author:** Goku ssj5

---

## Current Features

* **True 60 FPS Presentation & Logic Base:** Unlocks `cellGcmSetFlipMode` and scales the global engine time divisor from `30` to `60`.
* **Decoupled Battle HUD (`pass3` Bitmask Isolation):** Detects the active battle node (`0x008765a8`) in the scene tree and skips HUD update pass bit `13` (`0x00002000`) on odd frames, keeping health bars and battle counters at normal speed without affecting minimap clearing, camera smoothing, or visual effects.
* **30Hz Menu & UI Parity Skip:** Hooks `FUN_00329f1c` (ported from update `01.02` `FUN_0032a078`) to skip odd-frame updates, preserving native menu navigation and transition speeds.
* **Normalized Combat & Animations:** Scales skeletal animation step accumulation (`0.5f`), facial animation sync (`1.0f`), active entity/hitbox time scales (`0.5f`), and global ground projectile lifetimes (`0.5f`).
* **Optional Battle Timer Override:** Includes a commented memory patch (`0x00101464`) allowing users to easily extend the default `300s` match timer (e.g., `1000s`).

---

## Deep Dive: Animation Step & Hitbox Normalization

### 1. Skeletal Animation Step Halving (`0x00503a68`)
When the global time divisor is doubled from `30` to `60`, the engine's skeletal animation playback loop executes twice as frequently per second, causing character attacks, combos, and movement cycles to play at 2x speed.
* **Fix Implementation:** A `calloc` hook at `0x00503a68` intercepts the animation delta step stored in floating-point register `f31` just before it is accumulated via `fadds f31, f0, f31`.
* **Execution:** It loads `0.5f` (`0x3f000000`) onto the stack (`-0x8(r1)`), reads it into `f12`, and executes `fmuls f31, f31, f12` before resuming at `0x00503a6c`. This halves the per-frame animation advance so total motion over 60 frames matches the original 30Hz timing.

### 2. Entity & Hitbox Time-Scale Fix (`0x00094ca8`)
Simply halving visual skeletal animations causes desynchronization between character models and their active hitboxes/hurtboxes, breaking combo links and hit registration.
* **Fix Implementation:** A `calloc` hook at `0x00094ca8` wraps the call to `FUN_000c51ac` (which computes the entity's internal time-step scalar in `f1`).
* **Execution:** After `FUN_000c51ac` returns `f1`, the hook inspects the entity state pointer at `0x8(r29)`:
  * If `0x8(r29) != 0` (active entity/combat state), `f1` is multiplied by `0.5f` (`fmuls f1, f1, f0`), scaling active hitbox windows and entity physics down to match the 60Hz tick rate.
  * If `0x8(r29) == 0` (base/default state), `f1` is set directly to `0.5f` (`fmr f1, f0`).

---

## Technical Breakdown

| Address | Type | Function / Purpose |
| :--- | :--- | :--- |
| `0x002fe81c` | `be32` | Sets `cellGcmSetFlipMode` parameter (`li r4, 1`) to unlock 60Hz output. |
| `0x002fe688` | `be32` | Updates the global engine time divisor from `30` (`0x1e`) to `60` (`0x3c`). |
| `0x008d5d14` | `be32` | Locks facial animation sync multiplier to `1.0f` (`0x3f800000`). |
| `0x008cd160` | `be32` | Scales global projectile lifetime multiplier to `0.5f` (`0x3f000000`). |
| `0x00101464` | `be32` | *(Commented)* Optional match timer override (`li r27, 1000` / `0x3b6003e8`). |
| `0x002fe784` | `calloc` | Traverses the object tree on odd frames to detect battle node `0x008765a8` and flag `0x24(r12)`. |
| `0x000cd3e8` | `calloc` | Filters `pass3` subsystem loop using bitmask `0x00002000` (System 13) on odd frames. |
| `0x00329f1c` | `calloc` | Enforces 30Hz parity skip (`blr` on odd frames) for UI and menu motion updates. |
| `0x00503a68` | `calloc` | Multiplies skeletal animation delta accumulator (`f31`) by `0.5f`. |
| `0x00094ca8` | `calloc` | Normalizes entity and hitbox time scale returned by `FUN_000c51ac` (`0.5f`). |

---

## Known Issues & Limitations

* **Incomplete Gameplay Timing Mechanics:** Core combat mechanics and sub-timers are not yet 100% normalized across all movesets, aerial states, and special interactions.
* **Story Mode Crash (Menu Parity Hook):** The 30Hz menu parity skip hook at `0x00329f1c` currently causes a crash when entering or progressing through **Story Mode** (J-Adventure).
* **Aerial Projectiles:** Certain aerial-specific projectile trajectories (`FUN_00058c3c` / constant `0x008cc82c`) still require dedicated gravity and velocity normalization.

> **Full Documentation Coming Soon:** This release covers the current patch state. A complete reverse-engineering breakdown documenting every memory address, function hook, and engine discovery made during development will be published soon.

---

## Installation

1. Open **RPCS3** and ensure **J-Stars Victory VS+** (`BLUS31519`, version `01.00`) is installed.
2. Locate your RPCS3 patches directory:
   * **Windows:** `<RPCS3_Folder>/patches/`
   * **Linux:** `~/.config/rpcs3/patches/`
3. Place `imported_patch.yml` (or merge its contents into `patch.yml`) inside the `patches` folder.
4. In RPCS3, right-click **J-Stars Victory VS+** $\rightarrow$ **Manage Game Patches**.
5. Expand `PPU-db1e09abb1a2785532b89e9a366d2510ba8e070c`, enable **60 FPS**, and click **Save**.
6. Under **GPU** settings in RPCS3, set **VSync** to `Off` (or `On` on a 60Hz display) and **Framelimit** to `60` or `Auto`.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

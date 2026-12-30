# Base Kit — Terrain ID Layer, Surface Override Stack, Actor Sound Brain & Unified Acoustics Architecture

> **Status:** Planning & Architecture Specification (Ready for Implementation)
> **Target Layer:** `src/core/` (Pure Headless — zero DOM, Canvas, React, `localStorage`, or VTT globals) + `src/games/<id>/areas/` + `src/games/<id>/sim.ts` + `src/games/<id>/render.ts`
> **Ruleset Integration:** Extends `src/core/rulesetCalculator.ts` (`SIMPLE_5E_CALCULATOR` & `PF2E_CALCULATOR`), `src/core/classRegistry.ts`, and `src/core/grid.ts`.
> **Proposed Catalog Micro-Elements:** `#150`–`#161` (see Section 9).

---

## 1. Architectural Vision & Core Principles

Rather than scattering hardcoded terrain checks (`rug ? 3 : 6`), single-player noise slots (`state.noise`), and ad-hoc environmental push/drag math inside individual game `sim.ts` files, Base Kit separates **ground identity**, **surface physics/acoustics**, **actor acoustic identity**, and **world sound propagation** into cleanly decoupled headless modules:

1. **Single Static Terrain ID Grid (`TerrainLayer`)** — The map stores *what the ground is* (1 byte per tile, shared across all players and NPCs). It is NOT called a "noise map" because the same Terrain ID drives footstep noise, sound dampening, movement speed, river currents, hazards, and SFX.
2. **Data-Driven Terrain Lookup Table (`TerrainRegistry`)** — Maps each `TerrainId` (`0..255`) to its immutable physical and acoustic parameters.
3. **Surface Override Stack (`SurfaceResolver`)** — Resolves the effective surface beneath an actor's feet in strict top-to-bottom priority: **Dynamic Rideable Platform** (drifting log, boat, plank) → **Dynamic Ground Decal** (ice patch, oil slick, dropped rug) → **Static `TerrainLayer` tile**.
4. **Precomputed Cached Actor "Sound Brain" (`ActorSoundBrain`)** — All heavy RPG math (Race, Class, DEX, INT/WIS awareness, Stealth skill, Armor weight/material, Footwear/Gear, Encumbrance, Persistent Conditions) is computed **once at map prep** and re-evaluated **only on dirty-flag invalidation** inside the active `RulesetCalculator` (`simple-5e` or `pf2e`). Zero stat math runs during movement ticks.
5. **O(1) Step-Time & Event-Time Sound Evaluator (`SoundEmitter`)** — Fires only on discrete sound events (a footstep landing ~2–3×/sec, speaking, opening a creaky door, combat clang, throwing a coin). Combines the cached `ActorSoundBrain` + resolved surface + gait + active spells/powerups + local ambient masking in ~5 arithmetic ops, then feeds the resulting sound budget into `Grid.computeField(..., 'sound')` and a multi-actor `SoundRipple[]` pool.

### Performance Proof (Why Cached Sound Brain + Shared Terrain ID Wins)
* **Memory:** A `51×33` map's `TerrainLayer` is a single `Uint8Array(1683)` (~1.6 KB total), shared by 1 player or 6 players + 30 NPCs. No per-player duplicate grids and no map re-baking when spells, gait, or encumbrance change.
* **CPU:** 6 players + 20 moving NPCs = ~78 footsteps/sec. At ~50 nanoseconds per O(1) step calculation, total footstep math is **~0.004 ms/sec** (<0.001% of one 16.6 ms frame). Heavy character math runs **0 times per frame** (only on map prep or discrete gear/stat/buff changes).

---

## 2. Decoupled System Components

| # | Component | Proposed File | Responsibility (Single Purpose) | Knows About | Does NOT Know About |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Terrain Registry (Lookup Table)** | `src/core/terrainRegistry.ts` | Authoritative static catalog of `TerrainId` → physical, acoustic, flow, hazard & SFX properties. | Pure data types only | Maps, actors, rulesets, rendering |
| 2 | **Static Terrain ID Map Layer** | `src/core/terrainLayer.ts` | Compact `Uint8Array` grid (`cols × rows`) storing static base `TerrainId` per tile + painting helpers (`fill`, `rect`, `zone`). | `TerrainId`, grid bounds | Collision, actors, rulesets, audio |
| 3 | **Surface Override Stack & Dynamic Platforms** | `src/core/surfaceResolver.ts` | Manages movable/temporary surfaces (drifting logs, boats, ice patches, oil slicks), path movement, and O(1) top-down surface resolution under `(wx, wy)`. | `TerrainLayer`, `TerrainRegistry`, `Point2D` | Actor RPG stats, rendering, Web Audio |
| 4 | **Race & Armor Acoustic Tables** | `src/core/acousticTables.ts` | Static lookup tables for Race/Size weight profiles, Armor acoustic categories, Encumbrance tiers, and Persistent Condition acoustic flags. | Pure data types, `StatModifier` | Maps, simulation loop, rendering |
| 5 | **Actor Sound Brain (Ruleset Shim)** | `src/core/soundBrain.ts` + hooks in `src/core/rulesetCalculator.ts` | Pure ruleset-aware calculator that collapses all actor acoustic factors into a flat cached `ActorSoundBrain` snapshot inside `DerivedActorStats` (dirty-flag cached). | `ActorStatInputs`, `ClassDefinition`, `acousticTables`, active `RulesetCalculatorId` | Map tiles, footsteps timer, rendering |
| 6 | **Step-Time & Non-Footstep Sound Emitter** | `src/core/soundEngine.ts` | O(1) footstep evaluator + unified non-footstep sound event emitter (voice, doors, combat, spells, distractions, traps), ambient masking subtraction, and multi-actor `SoundRipple[]` pool. | `ActorSoundBrain`, `ResolvedSurface`, `AmbientMaskerZone`, `Grid.computeField` | Character sheet UI, Canvas2D, Web Audio |
| 7 | **Map Lifecycle Prep & Closure Orchestrator** | `src/core/mapLifecycle.ts` (and area hooks in `src/games/<id>/areas/`) | Standardizes `prepareAreaRuntime()` (opening prep) and `teardownAreaRuntime()` (ending closure) + automated sanity assertions. | `Grid`, `TerrainLayer`, `SurfaceResolver`, `DerivedStatsCache`, `SoundEngine` | React, DOM, localStorage |
| 8 | **Audio & Visual Acoustic Bridge (Shell/Renderer)** | `src/games/<id>/render.ts` & `src/shell/audio.ts` | Draws multi-actor categorized ripples (stealth/normal/loud/voice/distraction/masker) and triggers throttled surface-matched Web Audio SFX. | Read-only snapshots from `sim.ts` | Modifying simulation state |

---

## 3. System 1 & 2: Static Terrain ID Layer & Terrain Lookup Table

### 3.1 `Grid` vs. `TerrainLayer` Separation
Keep `Grid.cells` focused strictly on **physics & visibility** (`0=walkable`, `1=full-solid`, `2=legacy-dampened-compat`, `3=legacy-mud-compat`, `4=low-solid`). Add a sibling `TerrainLayer` (`Uint8Array` of length `cols * rows`) storing the semantic `TerrainId` (`0..255`).
* `Grid.computeField(..., 'sound')` reads `terrainRegistry[terrainLayer.at(idx)].soundDampeningCost` so carpets, tall grass, and heavy drapes naturally muffle sound propagation around walls, while stone halls and metal tunnels carry sound cleanly.

### 3.2 `TerrainDefinition` Schema (`src/core/terrainRegistry.ts`)
```ts
export interface TerrainDefinition {
  readonly id: number;                  // 0..255 compact Uint8Array index
  readonly slug: TerrainSlug;           // e.g. 'stone', 'carpet', 'river-downstream', 'wood-log'
  readonly label: string;
  readonly baseFootstepNoise: number;   // Base noise budget at standard walk (0..12 tiles)
  readonly creakNoiseSpike: number;     // Extra noise if actor fails INT/WIS awareness or runs (0..5)
  readonly soundDampeningCost: number;  // Tile traversal cost for sound BFS (1.0=open, 2.0=carpet/reeds)
  readonly moveSpeedMultiplier: number; // Movement scalar (1.0=normal, 0.55=mud/river, 1.15=ice slide)
  readonly flowVector: { vx: number; vy: number }; // Passive push in tiles/sec (e.g. river currents)
  readonly traction: number;            // 1.0=crisp stop, 0.2=icy drift
  readonly hazard: 'none' | 'wet' | 'slippery' | 'difficult' | 'drowning' | 'burning';
  readonly grantsWetBootsSteps: number; // >0 stamps temporary 'wet-boots' condition on exit
  readonly footstepSfxKey: string;      // Maps to public/audio/ surface clip
  readonly stealthModBonus: number;     // Optional situational stealth modifier
}
```

### 3.3 Starter Terrain Lookup Table (Tuned Reference Values)

| ID | Slug | Base Noise (Walk) | Creak Spike | Sound Dampen Cost | Move Speed Mult | Flow Vector (tiles/s) | Hazard / Wet Steps |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `stone` | `6.0` | `0.0` | `1.0` | `1.00` | `(0, 0)` | `none` / `0` |
| `1` | `carpet` | `2.5` | `0.0` | `2.0` | `1.00` | `(0, 0)` | `none` / `0` |
| `2` | `wood` | `5.5` | `0.5` | `1.1` | `1.00` | `(0, 0)` | `none` / `0` |
| `3` | `creaky-wood` | `6.5` | `3.5` | `1.1` | `1.00` | `(0, 0)` | `none` / `0` |
| `4` | `gravel` | `8.5` | `2.5` | `1.0` | `0.95` | `(0, 0)` | `none` / `0` |
| `5` | `forest-floor` | `4.5` | `2.0` | `1.6` | `0.92` | `(0, 0)` | `none` / `0` |
| `6` | `sand` | `4.0` | `0.0` | `1.4` | `0.80` | `(0, 0)` | `difficult` / `0` |
| `7` | `mud` | `6.0` | `1.5` | `1.3` | `0.62` | `(0, 0)` | `difficult` / `8` |
| `8` | `shallow-water` | `8.0` | `1.5` | `1.2` | `0.65` | `(0, 0)` | `wet` / `10` |
| `9` | `stream-upstream` | `7.5` | `1.0` | `1.2` | `0.70` | `(0, -0.65)` | `wet` / `10` |
| `10` | `stream-downstream` | `7.5` | `1.0` | `1.2` | `0.70` | `(0, +0.65)` | `wet` / `10` |
| `11` | `river-upstream` | `8.5` | `1.5` | `1.1` | `0.48` | `(-1.35, 0)` | `wet` / `12` |
| `12` | `river-downstream` | `8.5` | `1.5` | `1.1` | `0.48` | `(+1.35, 0)` | `wet` / `12` |
| `13` | `deep-water-still` | `7.0` | `0.0` | `1.2` | `0.35` | `(0, 0)` | `drowning` / `14` |
| `14` | `metal-grate` | `9.5` | `2.0` | `0.9` | `1.00` | `(0, 0)` | `none` / `0` |
| `15` | `ice` | `5.0` | `1.0` | `0.9` | `1.10` | `(0, 0)` | `slippery` / `0` |
| `16` | `wood-log` | `4.5` | `1.0` | `1.1` | `0.95` | `(0, 0)` *(uses platform velocity)* | `none` / `0` |

> **Directional Currents Note:** `flowVector` on a terrain type provides a default direction, and individual `TerrainZone` placements on a map may also specify an optional `flowOverride: { vx, vy }` so a single `river-current` terrain ID can flow east, west, north, or diagonally on any map without bloating IDs.

---

## 4. System 3: Surface Override Stack (Dynamic Platforms & Decals)

When querying what is beneath an actor at world position `(wx, wy)`, `resolveSurfaceAt(wx, wy, terrainLayer, dynamicSurfaces)` resolves in strict priority order:

1. **Layer 1 — Dynamic Rideable Platforms (`kind: 'platform'`, highest `zOrder` first):**
   * Examples: floating `wood-log` moving along river waypoints, ferry raft, drawbridge, minecart.
   * Data: `{ id, kind: 'platform', terrainId: 'wood-log', bounds (rect or circle), zOrder, path, speedTilesPerSec, velocity: { vx, vy }, carryRiders: true }`.
   * **Behavior:** Overrides the underlying river tile completely! The actor receives `wood-log` footsteps, ignores the river's `flowVector` & `wet` hazard, and receives `actor.x += platform.velocity.vx * dt; actor.y += platform.velocity.vy * dt` even when standing still.
2. **Layer 2 — Dynamic Ground Decals / Temporary Surfaces (`kind: 'decal'`, highest `zOrder` first):**
   * Examples: summoned ice bridge (`ice`), spilled oil/grease (`slippery`), laid-down rug (`carpet`), shattered glass (`gravel`-like spike).
   * Data: `{ id, kind: 'decal', terrainId, bounds, zOrder, ttlSec? }`.
   * **Behavior:** Overrides `terrainId` and local hazard/noise without moving the actor.
3. **Layer 3 — Static Map `TerrainLayer` (Fallback Base Ground):**
   * Always returns a valid `TerrainDefinition` in O(1) (`terrainLayer.atWorld(wx, wy)`).

---

## 5. System 4: Cached Actor "Sound Brain" — Exact Math & Parameters

The **Actor Sound Brain** (`ActorSoundBrain`) lives inside `DerivedActorStats` (`src/core/rulesetCalculator.ts`). It is **precomputed once at map prep** and re-run **only when `markActorStatsDirty(cache)` is called** (gear swap, class/level change, armor change, encumbrance tier change, condition applied/expired, or ruleset switch).

### 5.1 Input Factor Tables (`src/core/acousticTables.ts`)

#### A. Race & Size / Weight (`raceId`)
| Race / Size Preset | Size | `raceMult` | `raceFlat` | Notes |
| :--- | :---: | :-: | :-: | :--- |
| `gnome` / `halfling` / `goblin` | Small | `0.82` | `-0.5` | Light frame, nimble footfall |
| `elf` / `wood-elf` / `sylph` | Medium (Light) | `0.90` | `-0.25` | Naturally soft-footed |
| `human` / `tiefling` / `half-elf` | Medium | `1.00` | `0.0` | Baseline reference |
| `dwarf` | Medium (Dense) | `1.08` | `+0.25` | Stocky stride, heavy boots |
| `half-orc` / `dragonborn` | Medium (Heavy) | `1.18` | `+0.5` | Heavy muscular tread |
| `goliath` / `ogre` / `large` | Large / Powerful Build | `1.30` | `+1.0` | Ground-thumping steps |

#### B. Class Training (`ClassDefinition.noiseMultiplier`)
| Class | `classMult` | Rationale |
| :--- | :-: | :--- |
| `thief` / `rogue` | `0.85` | Weight-shifting heel-to-toe stealth training |
| `ranger` / `monk` | `0.90` | Wilderness tracking / balance mastery |
| `bard` / `wizard` / `mage` | `1.00` | Standard civilian stride |
| `cleric` / `fighter` | `1.20` | Martial stride & combat kit |
| `paladin` / `barbarian` | `1.30` | Heavy commanding stride |

#### C. Dexterity (`dexMod` — Physical Balance & Foot Placement)
* Formula: `dexMult = clamp(1.0 - 0.04 * dexMod, 0.72, 1.20)`
* Examples: `DEX 18 (+4)` → `0.84x` (`-16%`); `DEX 10 (+0)` → `1.00x`; `DEX 6 (-2)` → `1.08x` (`+8%`).

#### D. Intelligence & Wisdom (`intMod`, `wisMod` — Situational Awareness)
* Smart, observant characters recognize loose gravel, creaky floorboards, and echoey stone, and know *when* to soften their step; dim/oblivious characters stomp onto loud spots without noticing.
* Composite Awareness Score: `awarenessMod = 0.65 * intMod + 0.35 * wisMod`
* General Step Factor: `awarenessMult = clamp(1.0 - 0.025 * awarenessMod, 0.82, 1.18)`
* **Creak & Hazard Mitigation (`creakMitigation`):**
  `creakMitigation = clamp(0.15 + 0.12 * awarenessMod, 0.0, 0.75)`
  *(At step time, a tile's `creakNoiseSpike` is multiplied by `(1 - creakMitigation)` — so a high-INT/WIS character avoids almost all creak spikes on `creaky-wood` and `gravel`, while a low-INT brute triggers the full spike!)*

#### E. Stealth Skill / Proficiency (Ruleset-Swappable Shim!)
* **Simple 5e (`simple-5e`):**
  `stealthMult = clamp(1.0 - 0.025 * stealthMod, 0.72, 1.12)`
  *(Uses the 5e `stealthMod` already computed in `SIMPLE_5E_CALCULATOR`, including proficiency/expertise.)*
* **Pathfinder 2e (`pf2e`):**
  Tier step bonus from TEML rank (`untrained: +0.06`, `trained: -0.04`, `expert: -0.10`, `master: -0.16`, `legendary: -0.22`) combined with `clamp(-0.015 * dexMod, -0.08, +0.06)`.
  *(Prevents PF2e's `+level` scaling from collapsing noise to 0 at Level 8 while rewarding TEML mastery tiers cleanly!)*

#### F. Armor Weight & Material (`armorCategory`)
| Category | `armorMult` | `armorFlat` | `clankFloor` (min non-magical noise while moving) |
| :--- | :-: | :-: | :-: |
| `none` / `cloth` | `0.95` | `0.0` | `0` |
| `light` (soft leather, padded) | `1.00` | `0.0` | `0` |
| `medium` (hide, chain shirt, scale) | `1.15` | `+0.5` | `1.0` |
| `heavy` (chainmail, splint) | `1.32` | `+1.5` | `2.0` |
| `plate` (full plate) | `1.45` | `+2.0` | `3.0` |

#### G. Footwear & Gear Modifiers (`StatModifier[]`)
Uses our existing `StatModifier` pipeline with two new target keys:
* `'footstepNoiseMult'` (`op: 'mul'`) & `'footstepNoiseFlat'` (`op: 'add'`) & `'creakMitigation'` (`op: 'add'`).
* Examples:
  * *Soft-Soled Boots:* `footstepNoiseMult * 0.90`
  * *Boots of Elvenkind:* `footstepNoiseMult * 0.45`, `footstepNoiseFlat - 1.5`, `creakMitigation + 0.50`
  * *Iron-Shod Warboots:* `footstepNoiseMult * 1.18`, `footstepNoiseFlat + 1.0`
  * *Rattling Loot Sack / Heavy Chain Belt:* `footstepNoiseFlat + 1.0`

#### H. Encumbrance / Carry Weight (`encumbranceTier`)
| Tier | Load % | `encMult` | `encFlat` |
| :--- | :---: | :-: | :-: |
| `light` | `0–33%` | `1.00` | `0.0` |
| `medium` | `34–66%` | `1.10` | `+0.25` |
| `heavy` | `67–100%` | `1.25` | `+0.75` |
| `overloaded` | `>100%` | `1.45` | `+1.50` |

#### I. Persistent Conditions (`conditions: AcousticConditionId[]`)
| Condition | `condMult` | `condFlat` | Special Behavior |
| :--- | :-: | :-: | :--- |
| `limp` / `leg-injury` | `1.20` | `+1.0` | Uneven heavy drag |
| `wet-boots` / `muddy-boots` | `1.05` | `+1.5` | Squelch on hard floors; decrements on each dry step until `0` |
| `exhausted` | `1.15` | `+0.5` | Sloppy foot placement (`creakMitigation - 0.15`) |
| `blessed-step` / `feather-stride` | `0.80` | `-0.5` | Long-duration passive boon |

### 5.2 Exact Sound Brain Collapse Formula (Runs ONCE at Prep / Dirty-Flag)
```ts
const rawMult =
  race.mult *
  classDef.noiseMultiplier *
  dexMult *
  awarenessMult *
  stealthMult *
  armor.mult *
  encumbrance.mult *
  conditionsMult *
  gearNoiseMult;

const noiseMultiplier = clamp(round3(rawMult), 0.20, 2.50);

const noiseFlatOffset = clamp(
  race.flat + armor.flat + encumbrance.flat + conditionsFlat + gearNoiseFlat,
  -3.0,
  6.0
);

const creakMitigation = clamp(
  0.15 + 0.12 * awarenessMod + gearCreakMitigation + conditionsCreakDelta,
  0.0,
  0.85
);

const clankFloor = armor.clankFloor; // Ignored only by magical silence / levitate
```
**Output:** A tiny flat `ActorSoundBrain` object (`noiseMultiplier`, `noiseFlatOffset`, `creakMitigation`, `clankFloor`, plus an optional `breakdown` object for the Dev Inspector).

---

## 6. System 5: Step-Time O(1) Footstep & Non-Footstep Sound Math

### 6.1 Gait / Stance Table (`GaitId`)
| Gait | `gaitMult` | `creakFactor` | `stepIntervalSec` | Notes |
| :--- | :-: | :-: | :-: | :--- |
| `crawl` | `0.25` | `0.25` | `0.62s` | Prone/ultra-quiet |
| `sneak` | `0.40` | `0.40` | `0.44s` | Crouched stealth |
| `walk` | `1.00` | `1.00` | `0.36s` | Normal pace |
| `jog` | `1.35` | `1.25` | `0.29s` | Hurried pace |
| `dash` | `1.85` | `1.60` | `0.22s` | Sprint / loud impact |

### 6.2 Active Spells & Powerups (`ActiveAcousticOverrides`)
Evaluated in O(1) as flat flags on the actor at step time:
* **`silentStep` / `levitate` / `featherFall` / `insideSilenceZone`:** Hard-overrides footstep `budget = 0` immediately (early return — zero BFS!). *(Note: `levitate`/`featherFall` only mute footsteps, NOT voice or combat clangs; `insideSilenceZone` mutes ALL sound categories!)*
* **`passWithoutTrace`:** Applies `spellMult = 0.35`, `spellFlat = -4.0`, and `ignoreClankFloor = true`.

### 6.3 Ambient Masking (`AmbientMaskerZone[]`)
Environmental sound maskers (rolling thunder, waterfall, roaring hearth, loud tavern crowd) register `{ id, x, y, radiusTiles, maskingStrength, active }`:
* At step/event time, `localMasking = maxMaskingAt(wx, wy, activeMaskers)` (or global thunder mask when active).
* **Effective Heard Budget:** `effectiveBudget = Math.max(0, emittedBudget - localMasking)`.
* **Visual Clarity:** The player can still see a faint "masked" ripple indicator when thunder/waterfalls cover their footsteps, making ambient masking a readable tactical mechanic!

### 6.4 Complete Step-Time O(1) Formula
```ts
// 1. Magical silence / levitation early-out (0 work)
if (overrides.silentStep || overrides.levitate || overrides.insideSilenceZone) {
  return { budget: 0, masked: false, category: 'footstep', sfxKey: surface.footstepSfxKey };
}

// 2. Terrain base + awareness-mitigated creak spike
const effectiveCreak = surface.creakNoiseSpike * gait.creakFactor * (1 - brain.creakMitigation);
const terrainRaw = surface.baseFootstepNoise + effectiveCreak;

// 3. Apply gait + cached Sound Brain + active spell adjustments
const spellMult = overrides.passWithoutTrace ? 0.35 : 1.0;
const spellFlat = overrides.passWithoutTrace ? -4.0 : 0.0;
const scaled = terrainRaw * gait.gaitMult * brain.noiseMultiplier * spellMult + brain.noiseFlatOffset + spellFlat;

// 4. Enforce heavy-armor clank floor (unless negated by Pass Without Trace)
const floor = overrides.passWithoutTrace ? 0 : brain.clankFloor * Math.min(1, gait.gaitMult);
const emittedBudget = Math.max(0, Math.max(floor, scaled));

// 5. Subtract ambient masking (thunder / waterfall / hearth)
const effectiveBudget = Math.max(0, Math.round((emittedBudget - localMasking) * 10) / 10);
```

### 6.5 Unified Non-Footstep Sound Event Table (Same Sound Engine)
All non-footstep sounds pass through the exact same `emitWorldSound(engine, event)` function (checking `insideSilenceZone` and `localMasking`, running `Grid.computeField(..., 'sound')`, alerting listening NPCs, and pushing into `soundRipples[]`):

| Category | Event Example | Default Base Budget (Tiles) | Muted by `Levitate`? | Muted by `Silence Zone`? |
| :--- | :--- | :-: | :-: | :-: |
| `voice` | Whisper / Talk / Shout / NPC Bark | `2.5` / `6.5` / `14.0` / `6.0` | No | Yes |
| `door-container` | Smooth Door / Squeaky Hinge / Slam / Vault Grind / Chest Latch / Lockpick Snap | `3.0` / `8.5` / `11.0` / `12.5` / `4.0` / `6.0` | No | Yes |
| `combat` | Bow Twang / Melee Hit / Heavy Armor Clang / Body Drop | `5.0` / `9.0` / `11.5` / `7.5` | No | Yes |
| `spell` | Arcane Hum / Verbal Cast / Thunder/Fireball Blast | `4.0` / `7.5` / `18.0` | No | Yes |
| `distraction` | Coin/Pebble Toss / Knocker / Shattering Glass / Dropped Heavy Item | `8.5` / `10.0` / `13.0` / `8.0` | No | Yes |
| `trap-alarm` | Pressure Click / Dart Fire / Tripwire Bell / Alarm Gong | `5.5` / `7.0` / `13.5` / `20.0` | No | Yes |

---

## 7. Map Opening Prep & Ending Closure Routines ("Things to Watch For")

### 7.1 Opening Map Prep Routine (`prepareAreaRuntime`)
Every map/area MUST run this deterministic sequence once on entry (never inside the 60 Hz loop):
1. **Build Collision & Occlusion Grid (`Grid`):** Paint perimeter walls, doorways, pillars, full/low props, containers, and invisible typed `hiddenColliders`. Sync `grid.gates` for doors and secret doors.
2. **Paint Static `TerrainLayer`:** Fill map default floor (`area.defaultTerrainId`, e.g. `'stone'`), then stamp `area.terrainZones` in order (carpets, creaky halls, river bands, gravel paths).
3. **Spawn Dynamic Surfaces & Maskers:** Instantiate `area.dynamicSurfaces` (logs, boats, rugs) and `area.ambientMaskers` (fireplaces, waterfalls, rainstorm zones).
4. **Precompute Actor Sound Brains:** Run `getCachedDerivedStats()` once for each player and NPC so every actor enters frame 1 with a warm, cached `ActorSoundBrain`.
5. **Run Prep Sanity Assertions (Dev & Unit Tests):**
   * Every tile has a registered `TerrainId` in `TERRAIN_REGISTRY`.
   * Zero spawns, portals, exits, NPCs, waypoints, or powerup spots sit on solid (`1`/`4`) or `drowning` tiles without a platform.
   * Every dynamic platform's path waypoints remain inside map bounds.
   * Every `area` defines at least one secret door (`#89 v2`) and audited clickable glows.

### 7.2 Ending Map Closure / Area Transition Routine (`teardownAreaRuntime`)
**Critical pitfalls future agents MUST watch for when closing or transitioning a map:**
1. **Flush Ephemeral Acoustic State:** Clear `soundRipples[]`, reset the active `soundField` buffer, and clear pending distraction targets on old-area NPCs so stale sound waves never bleed across rooms or leak memory.
2. **Detach Platform Riders:** Explicitly clear `actor.ridingSurfaceId = null` and zero out residual platform carry velocity so a player exiting a map from a drifting log or boat does not glide sideways on the next map!
3. **Clear Map-Scoped Maskers & Decals:** Remove all map-owned `AmbientMaskerZone`s and temporary ground decals (`oil`, `ice`). Do **not** blindly wipe player-owned cross-map persistent conditions (e.g., `limp`, active `Silent Step` remaining timer, or equipped gear).
4. **Reuse Warm `ActorSoundBrain` Cache:** Do NOT needlessly force a full `DerivedStatsCache` recompute on room-to-room transition unless inventory/conditions changed — keep the cache clean so area transitions stay instant.
5. **Audio Ambience Crossfade & Stop:** Stop or smoothly fade map-scoped ambient audio loops (`waterfall`, `hearth`) so orphaned Web Audio nodes never stack across map transitions.
6. **Milestone-Only Persistence (Foundry Guardrail #3):** Never write ephemeral sound ripples, step counters, or platform tick coordinates to persistent storage / Foundry flags on exit.

---

## 8. "How to Set Up" & Code Commenting Rules for Future Agents

### 8.1 Adding a New Terrain Type (3 Steps)
1. Add the entry to `TERRAIN_REGISTRY` in `src/core/terrainRegistry.ts` with a unique numeric `id` and tuned `baseFootstepNoise`, `creakNoiseSpike`, `soundDampeningCost`, `moveSpeedMultiplier`, `flowVector`, and `footstepSfxKey`.
2. Add the matching surface clip key in `src/shell/audio.ts` (falling back to global `step-stone.mp3` if no custom clip exists).
3. Paint it in any map's `area.terrainZones` (or attach it to a dynamic object in `area.dynamicSurfaces`).

### 8.2 Adding a New Race, Armor, or Spell Acoustic Modifier
* **Race / Armor / Condition:** Add one row to `src/core/acousticTables.ts`. Both `simple-5e` and `pf2e` calculators pick it up automatically.
* **Gear / Talent:** Attach `{ stat: 'footstepNoiseMult', op: 'mul', value: ... }` or `{ stat: 'footstepNoiseFlat', op: 'add', value: ... }` to the item's `modifiers[]` and call `markActorStatsDirty(cache)` on equip/unequip.
* **Ruleset-Specific Formula Tweaks:** Update `computeActorSoundBrain(...)` in `src/core/soundBrain.ts` and add a unit test verifying both `simple-5e` and `pf2e` outputs.

### 8.3 Mandatory Code Comment Standard
Every new file in `src/core/` for this subsystem MUST open with a structured agent header block stating:
* **Purpose & Ownership** (what this module owns and what it intentionally delegates elsewhere)
* **Performance Contract** (`PRECOMPUTED ON DIRTY-FLAG` vs. `O(1) EVENT-TIME ONLY — NEVER 60Hz`)
* **Extension Points** (exact lines/tables future agents should update when adding new mechanics)

---

## 9. Proposed Micro-Elements Catalog (`#150`–`#161`)

Once approved and implemented, stage these 12 atomic micro-elements in `docs/new-micro-elements.md` and promote them into `catalog/index.json` (Schema v3):

| Proposed ID | Micro-Element Name | Decoupled Module | Foundry Compat |
| :-: | :--- | :--- | :---: |
| `#150` | **Static Terrain ID Map Layer** (`Uint8Array` semantic ground grid) | `src/core/terrainLayer.ts` | Compatible |
| `#151` | **Data-Driven Terrain Physical & Acoustic Registry** (noise, dampening, speed, flow, hazard) | `src/core/terrainRegistry.ts` | Compatible |
| `#152` | **Surface Override Stack & Dynamic Rideable Platforms** (logs, boats, bridges, ground decals) | `src/core/surfaceResolver.ts` | Compatible |
| `#153` | **Passive Flow & River Current Transport** (`flowVector` drift + platform rider carry) | `src/core/surfaceResolver.ts` | Compatible |
| `#154` | **Cached Actor Sound Brain (Dirty-Flag Acoustic Shim)** (Race, Class, DEX, INT/WIS, Stealth, Armor, Encumbrance, Conditions) | `src/core/soundBrain.ts` | Compatible |
| `#155` | **Awareness-Driven Creak & Loose-Surface Mitigation** (INT/WIS spotting creaky wood & gravel) | `src/core/soundBrain.ts` | Compatible |
| `#156` | **Gait & Stance Acoustic Scaling** (`crawl` / `sneak` / `walk` / `jog` / `dash`) | `src/core/soundEngine.ts` | Compatible |
| `#157` | **Acoustic Spell & Powerup Overrides** (`Silent Step`, `Pass Without Trace`, `Silence Zone`, `Levitate`) | `src/core/soundEngine.ts` | Compatible |
| `#158` | **Unified Non-Footstep World Sound Bus** (Voice, Doors, Combat, Spells, Distractions, Traps) | `src/core/soundEngine.ts` | Compatible |
| `#159` | **Ambient Sound Masking Zones (Inverse Sound)** (Thunder, waterfalls, fireplaces, crowds) | `src/core/soundEngine.ts` | Compatible |
| `#160` | **Multi-Actor Categorized Sound Ripple Pool** (Simultaneous player/NPC/world ripples) | `src/core/soundEngine.ts` + `render.ts` | Compatible |
| `#161` | **Map Lifecycle Prep & Teardown Contract** (`prepareAreaRuntime` / `teardownAreaRuntime` + sanity checks) | `src/core/mapLifecycle.ts` | Compatible |

---

## 10. Phased Implementation Roadmap (Once Approved)

1. **Phase A — Core Terrain & Surface Stack (`src/core/`):** Implement `terrainRegistry.ts`, `terrainLayer.ts`, `surfaceResolver.ts`, and pure-Node unit tests (including river current drift + drifting log rider override).
2. **Phase B — Cached Actor Sound Brain (`src/core/`):** Implement `acousticTables.ts`, `soundBrain.ts`, wire into `SIMPLE_5E_CALCULATOR` & `PF2E_CALCULATOR` (`rulesetCalculator.ts`), expose the Sound Brain breakdown in Dev Console → `System`, and verify with pure-Node tests (Gnome Thief vs. Half-Orc Paladin in Plate, high-INT vs. low-INT on `creaky-wood`).
3. **Phase C — Unified Sound Engine & Lifecycle (`src/core/` + `gilded-lock`):** Implement `soundEngine.ts` & `mapLifecycle.ts`, paint the Vault Room's static `TerrainLayer` (stone, woven carpets, creaky archive boards, metal vault threshold), wire multi-actor ripples + door/chest/bark non-footstep sounds, and add prep/teardown tests.
4. **Phase D — Documentation & Catalog Promotion:** Update `docs/MASTER_AGENT_GUIDE.md`, `AGENTS.md`, and stage `#150`–`#161` in `docs/new-micro-elements.md`.

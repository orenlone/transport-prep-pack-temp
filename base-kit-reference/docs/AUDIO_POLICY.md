# Foundry Arcade Base Kit — Audio Specification and Policy

This is the authoritative audio specification for the **Foundry Arcade Base Kit** and its games. It covers asset ownership, cue registration, playback, mastering, and the game-specific audio inventory for The Gilded Lock.

---

## 1. Two-Tier Audio Model

| Tier | Location | Purpose | Registered In |
|---|---|---|---|
| **Tier 1 — Shared Base Kit library** | `public/audio/sfx/` and `public/audio/ambience/` | Reusable sound effects and ambience loops. | `src/core/audioCues.ts` (`SFX_FILES`, `AMBIENCE_FILES`) |
| **Tier 2 — Game-specific audio** | `public/games/<game-id>/audio/` | Character voiceovers, custom effects, boss stings, and game-specific versions of shared cues. | `src/games/<game-id>/assets.ts` (`EXTRA_SFX` and optional `AUDIO_OVERRIDES`), passed on `GameModule` |

Keep common UI clicks, footsteps, hits, loot sounds, and result cues in the shared library so games can reuse one copy. Use the game-specific path for audio bound to a particular game. That path is part of the app’s publicly served assets. Keep developer instructions in `docs/`. The current ambience player resolves tracks from `AMBIENCE_FILES`, including the Vault Gallery ambience.

---

## 2. How Cue Resolution Works (`resolveSfxUrl`)

All simulations stay **100% headless** (`src/games/<id>/sim.ts` never touches `AudioContext` or `window`). Simulations only emit declarative `SimEvent` objects:

```ts
events.push({ type: 'sfx', cue: 'guard-alert', volume: 0.78 });
events.push({ type: 'sfx', cue: 'guard-scream-west', volume: 0.85 });
```

When `ArcadeShell` loads or switches a game, it calls:

```ts
audioRef.current?.setGameAudio(game.extraSfx, game.audioOverrides);
```

When `ArcadeAudioEngine.playSfx(cue)` runs, `resolveSfxUrl` in `src/core/audioCues.ts` selects the first available registration in this order.

1. **`game.audioOverrides[cue]`** — Per-game replacement for a global `SfxCue` (only affects the active game).
2. **`game.extraSfx[cue]`** — Game-specific cue or a recorded version of a synthesized cue for this game.
3. **`SFX_FILES[cue]`** — Shared Base Kit sound effect (`/audio/sfx/<slug>.mp3`).

The engine plays a Web Audio fallback when the cue has no registered URL or the selected file fails to load or decode. A failed game-specific file uses that fallback. URL precedence chooses a registration before any file is fetched.

### URL-Keyed Buffer Cache
`ArcadeAudioEngine` caches decoded `AudioBuffer` objects by **resolved URL**, not by cue name:
- Global clips decode once and are reused across every game.
- If Game A overrides `'guard-alert'` with `/games/a/audio/alert.mp3`, Game B still hears `/audio/sfx/guard-alert.mp3` with zero cache collision.

---

## 3. Adding Game-Specific Audio (Example: *The Gilded Lock*)

1. Put the normalized clip in the game’s audio folder.
   ```text
   public/games/gilded-lock/audio/guard-scream-west.mp3
   ```
2. Register the cue and its URL in `src/games/gilded-lock/assets.ts`.
   ```ts
   export const EXTRA_SFX: Record<string, string> = {
     'guard-scream-west': '/games/gilded-lock/audio/guard-scream-west.mp3',
   };
   ```
3. Reuse the simulation’s existing cue when replacing a synth. A new cue needs an event or bark entry that refers to it. For example, emit `{ type: 'sfx', cue: 'guard-scream-west', volume: 0.9 }` from the game simulation.
4. To replace a shared `SfxCue` for just one game, pass its `AUDIO_OVERRIDES` map as `audioOverrides` on that game’s module.

For a sound intended for multiple games, put the file in `public/audio/sfx/` and register it in `SfxCue` and `SFX_FILES` in `src/core/audioCues.ts`. Register shared ambient loops in `AMBIENCE_FILES` and select the track in the game or area definition. The browser serves `public/` at its URL root, so the cue URLs begin with `/audio/` or `/games/`.

---

## 4. Technical Mastering & Playback Rules

- **One-shot SFX (`.mp3`).** Use 48 kHz stereo MP3 at 192 kbps. Trim silence at the start and peak-normalize to approximately `-1.0 dB`. Aim for `0.15–0.35 s` for short UI, coin, and chest cues.
- **Ambient Loops (`.ogg`):** 48 kHz stereo Vorbis (`-q:a 5`), 30–60 s seamless equal-power crossfade wrap, normalized to **`-22.0 LUFS ± 0.5 LU`** with a `-2 dB` limiter so gameplay SFX cut cleanly through the bed.
- **Dynamic Tension Layer:** `amb-tension-pulse.ogg` crossfades automatically from `hud.tension` (`0..1`) via Web Audio gain ramping.
- **Natural Stone Footsteps Rule:** Never loop a harsh single-step click rapidly on stone. Emit `{ type: 'footstep-loop', surface, moving, speed }`; `ArcadeAudioEngine` plays the gentle 10-second `step-stone.mp3` clip once softly on movement start, fades cleanly on stop, and enforces natural breathing silence (`4.5s–14s` cooldown) between triggers. Carpet (`step-carpet.mp3`) and mud (`step-mud.mp3`) trigger soft stride-spaced one-shots.
- **Per-Area Ambience:** Multi-area games declare each room's ambient track (`audio.ambience`) inside its `areas/<room-id>/index.ts` manifest and emit `{ type: 'ambience', track }` upon area transition.
- **Audit Baseline (Current Global Library):** `24 / 24` global SFX are connected; `7 / 8` ambient tracks are connected (`amb-weather-rain.ogg` is staged for future weather modifiers).

---

## 5. Phase 2 NPC Barks, Ambience Ducking & Synth Fallbacks

- **Bark pools (`src/core/audioBarks.ts`).** NPC barks use `BarkManager` for shuffle bags, cooldowns, priority, and synchronized speech bubbles. Each entry names its `audioCue`.
- **Canonical Per-Game Bark Folder Convention:**
  ```text
  public/games/<game-id>/audio/barks/<npc-id>/<category>/<clip-id>.mp3
  ```
  `audioFolder` is authoring metadata. Match the entry’s `audioCue` to an explicit `EXTRA_SFX` registration. For distinct recorded lines in a pool, give each line a distinct cue and register each one.
- **Synthesized cues.** `SynthesizedSfxCue` lists the built-in foley and bark placeholders. A registered clip for the same cue takes over when it decodes successfully.
- **Ambience ducking.** The current engine ducks ambience in the synth fallback for `bark-*` cues. Buffered recordings play through a separate path. Verify the recorded voice mix when adding a clip.
- **Design history.** See [the Phase 2 audio proposal](planning/BASE_KIT_AUDIO_AND_BARK_ARCHITECTURE_PROPOSAL.md) for background.

## 6. The Gilded Lock cue inventory

The Gilded Lock currently uses the shared library and synthesized cues. Its `EXTRA_SFX` registry is empty. Put its recorded effects or voices in `public/games/gilded-lock/audio/` when adding them. Paths in the table are relative to that folder.

| Cue | Suggested asset path | Current synth or intended use |
|---|---|---|
| `coin-gain` | `coin-gain.mp3` | Metallic coin clinks for currency pickups |
| `chest-open` | `chest-open.mp3` | Latch and hinge for opening a container |
| `chest-locked` | `chest-locked.mp3` | Lock rattle when trying a locked container |
| `body-drop` | `body-drop.mp3` | Body and gear thump after a takedown |
| `bark-reinforce` | `barks/vault-sentry/reinforce/<clip-id>.mp3` | Reinforcement call |
| `bark-alert` | `barks/vault-sentry/suspicious/<clip-id>.mp3` or `barks/vault-sentry/fear/<clip-id>.mp3` | Shared placeholder for current suspicion and fear lines |
| `bark-dialog` | `barks/bram-lookout/dialog/<clip-id>.mp3` | Bram the Look-Out dialogue |
| `dart-throw` | `dart-throw.mp3` | Dart release |
| `bow-release` | `bow-release.mp3` | Bowstring and arrow release |
| `secret-reveal` | `secret-reveal.mp3` | Secret-door discovery |
| `sabotage-arm`, `sabotage-blast` | `sabotage-arm.mp3`, `sabotage-blast.mp3` | Available sabotage cues for supported mechanics |
| `guard-scream-*` | `barks/vault-sentry/fear/<clip-id>.mp3` | Example naming for future guard-specific recordings. Current fear entries use `bark-alert`. |


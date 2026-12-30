# Foundry Arcade Base Kit — Audio & NPC Bark Architecture Proposal

> **Scope:** Complete sound design, folder layout, headless bark manager, and multi-platform audio pipeline for **Standalone / Steam**, **Owlbear Rodeo**, and **Foundry VTT (5e & PF2e)**.
> **Design Principle:** Every gameplay event emits a **pure headless cue ID** (`SimEvent`). The simulation never touches Web Audio or `.mp3` files; `ArcadeAudioEngine` (`src/shell/audio.ts`) resolves real recorded files first and falls back automatically to tuned procedural Web Audio synths so the game always sounds alive during development and upgrades effortlessly the moment voice/foley recordings are dropped into folders.

---

## 1. The 4-Layer Audio Architecture

| Layer | Bus & Target Loudness | Responsibility | Folder Location |
|---|---|---|---|
| **Layer 1: Ambience & Tension Bed** | `ambienceGain` · **-22 LUFS** (seamless `.ogg` loops) | Room atmosphere (`vault`, `marsh`, `outpost`, `crypt`, `dockside`), reactive low-pass filter & subtle swell as `tension` rises (`0.0 → 1.0`). Automatically ducks `-5 dB` for `0.8s` when an NPC bark plays. | `public/audio/ambience/<track>.ogg` |
| **Layer 2: Global Shared Foley & UI SFX** | `sfxGain` · **-12 LUFS / -1 dBTP** (short `< 450ms` `.mp3`) | Universal Base Kit cues reused across all games: `coin-gain`, `chest-open`, `chest-locked`, `dart-throw`, `bow-release`, `secret-reveal`, `sabotage-arm`, `sabotage-blast`, `body-drop`, `step-stone`, `key`, `unlock`, `hit`, `win`, `lose`. | `public/audio/sfx/<cue>.mp3` |
| **Layer 3: Scenario & Weapon Overrides** | `sfxGain` · **-12 LUFS** | Per-game private SFX (`extraSfx`) and per-game overrides (`audioOverrides`) plus weapon-bound cues defined on `WeaponSpec` (`fireSfx`, `hitSfx`, `missSfx`) so swapping from Dagger to Shortbow to Broadsword automatically swaps sound identity. | `public/games/<game-id>/audio/<cue>.mp3` |
| **Layer 4: Folder-Backed NPC Barks & Voiceovers** | `barkGain` · **-14 LUFS** (mono 44.1kHz `.mp3`/`.ogg`, `0.5s–2.8s`) | Guard alerts, reinforcement shouts (`#136 proximity-alert`), panic screams (`#94`), defensive callouts (`#137`), and clickable NPC dialog (`#138`). Driven by `BarkManager` (`src/core/audioBarks.ts`) with anti-repeat shuffle-bag, priority ducking, and **synced diegetic floating subtitles**. | `public/games/<game-id>/audio/barks/<group>/<category>/<clip>.mp3` |

---

## 2. Folder-Backed NPC Bark Pool System (`src/core/audioBarks.ts`)

### Why Barks Need a Dedicated Headless Manager
Naive `playSfx('guard-alert')` calls cause three classic game-audio failures:
1. **Machine-gun overlap** when 3 guards spot the player on the same tick.
2. **Repetitive robotic loops** when RNG picks the same voice line twice in a row.
3. **Silent failure** when an actor has no recorded `.mp3` yet or the player is playing muted.

### How `BarkManager` Solves All Three (100% Pure Headless)
- **Shuffle-Bag Selection (No Back-to-Back Repeats):** Each bark pool (`BarkPoolSpec`) contains an array of `BarkEntry` items (`{ id, text, audioCue, audioUrl?, durationSec? }`). `BarkManager` cycles through all entries in seeded random order before reshuffling, guaranteeing zero consecutive repeats.
- **Two-Tier Cooldown & Priority Gate:**
  - **Per-NPC Cooldown** (default `3.2s` for ambient/alert, `0.4s` for direct player clicks on `#138` dialog NPCs so clicking always feels responsive).
  - **Global Bark Cooldown** (default `1.2s` across all non-click barks) with **Priority Preemption**:
    - Priority `4`: `clickable-dialog` (`#138`, direct user click always responds)
    - Priority `3`: `proximity-alert` (`#136`, reinforcement callout)
    - Priority `2`: `alert` / `fear` (`#94` scream / spot)
    - Priority `1`: `defensive` / `suspicious` / `ambient`
- **Synced Diegetic Subtitles:** Every accepted bark returns an `ActiveBarkBubble` (`{ id, actorId, x, y, text, category, remaining, maxDuration }`) rendered directly above the speaker's upright VTT token in `render.ts`, AND emits a `SimEvent` (`{ type: 'sfx', cue: entry.audioCue }`) so `ArcadeAudioEngine` plays the matching voice file (or procedural vocal-cadence cue fallback until recordings are dropped in).

### Canonical Bark Folder Structure
```text
public/games/gilded-lock/audio/
├── instructions.md                 # Human-facing audio drop-in guide (already live)
└── barks/
    ├── vault-sentry/
    │   ├── alert/                  # "Hold it right there!", "Who's in the gallery?"
    │   ├── reinforce/              # #136: "Guards! To the vault!", "Intruder! Cut off the lane!"
    │   ├── suspicious/             # "Did you hear that?", "Show yourself..."
    │   ├── defensive/              # #137: "Taking cover!", "Hold the choke point!"
    │   └── fear/                   # #94: "Get it away!", "Fall back!"
    └── bram-lookout/
        └── dialog/                 # #138: 4 clickable whispered heist tips
```

> **Zero-Code Drop-In Rule:** When a sound designer or user drops `reinforce-01.mp3` into `public/games/gilded-lock/audio/barks/vault-sentry/reinforce/` and registers it in `assets.ts`'s `EXTRA_SFX` (or matches a cue slug), `ArcadeAudioEngine` automatically prefers the recorded `.mp3` over the built-in synth fallback—zero `sim.ts` edits required.

---

## 3. Entity-Bound Weapon & Action Audio Hooks (`#139`, `#131`, `#89 v2`, `#132`)

Every `WeaponSpec` (`src/core/playerProfile.ts`) declares its own audio cues:

| Weapon ID | Attack Type | `fireSfx` | `hitSfx` | `missSfx` | Gameplay Acoustic Cost (`#47`) |
|---|---|---|---|---|---|
| `shadow-dagger` | Melee / Backstab | `dagger-slash` (uses `hit` / crisp steel swish) | `body-drop` / `hit` | `footstep` | `2` (stealth) / `4` (frontal) |
| `deadly-dart` | `#131` Ranged Projectile | `dart-throw` (airy blowgun/flick whoosh) | `hit` | `pebble` (wall clink distraction!) | `1` (launch) + `8` (wall impact distraction) |
| `hunter-shortbow` | `#131` Ranged Projectile | `bow-release` (taut string twang + fletch hiss) | `hit` | `pebble` | `5` (launch) + `10` (wall impact) |
| `steel-broadsword` | Heavy Melee Cleave | `sword-swing` (deep metallic whoosh) | `hit` | `chest-locked` | `10` (loud heavy clash!) |

Additional Phase 2 Base Kit cues added to `SfxCue` (`src/core/audioCues.ts`) and synthesized in `src/shell/audio.ts`:
- `bark-alert` — sharp brassy two-tone vocal-cadence alert sting (yields to recorded guard voice)
- `bark-reinforce` — urgent rising horn/shout cadence for `#136` proximity-alert pulls
- `bark-dialog` — warm soft low-register murmur chime for `#138` neutral NPC clickable dialog
- `dart-throw` — ultra-crisp 110ms filtered air-flick whoosh (`#131`)
- `bow-release` — taut 190ms bowstring pluck + air whistle (`#131`)
- `secret-reveal` — ethereal shimmering harmonic chime (`#89 v2`)
- `sabotage-arm` — tight mechanical ratchet + countdown beep (`#132`)
- `sabotage-blast` — punchy sub-bass detonation + debris crackle (`#132`)

---

## 4. Natural Footsteps & Spatial Noise Preservation

Per **Foundry VTT Hard Guardrail #5**:
- Stone walking continues using the natural 10-second `step-stone.mp3` clip played softly on movement bursts with natural silence cooldowns—never rapid machine-gun looping.
- `PlayerProfile.noiseMultiplier` scales the **gameplay acoustic wave radius** (e.g., Fighter at `1.35×` emits visibly and mechanically wider noise rings than Thief at `0.85×`, while `Shift` shrinks the player's emitted wave without altering guard vision/hearing stats).

---

## 5. Multi-Platform Audio Readiness

| Target Platform | How Base Kit Audio Runs |
|---|---|
| **Standalone Browser / Steam (Electron/Tauri)** | Runs `ArcadeAudioEngine` directly using relative `/audio/...` and `/games/<id>/audio/...` assets packaged locally. |
| **Owlbear Rodeo Extension** | Uses identical Web Audio engine inside the popover/stage iframe, unlocking cleanly on first pointer gesture. |
| **Foundry VTT (5e / PF2e)** | Either plays through `ArcadeAudioEngine` inside the Arcade Canvas App OR forwards `SimEvent` `{ type: 'sfx', cue }` into `foundry.audio.AudioHelper.play()` with optional `broadcast: true` for multiplayer party sync. |

---

## 6. Immediate Implementation Checklist (Executed in Phase 2)
1. Add the 8 new Phase 2 cues to `src/core/audioCues.ts` and implement crisp procedural synth fallbacks + ambience bark-ducking in `src/shell/audio.ts`.
2. Build pure headless `src/core/audioBarks.ts` (`BarkManager`, shuffle-bag, cooldowns, priority preemption, `ActiveBarkBubble`).
3. Wire Guard Barks (`alert`, `reinforce`, `suspicious`, `fear`) and **Bram the Look-Out** clickable dialog barks (`#138`) into *The Gilded Lock* (`sim.ts` + `render.ts` diegetic speech bubbles).
4. Document the cue registration workflow and game-specific inventory in the [Base Kit audio specification](../AUDIO_POLICY.md).

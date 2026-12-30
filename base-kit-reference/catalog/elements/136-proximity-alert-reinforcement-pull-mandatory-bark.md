# #136 — Pull nearby allied NPCs on alarm with mandatory shuffle-bag bark audio and speech bubble

- **Technical Name:** proximity-alert (Aggro / Reinforcement Pull + Mandatory Bark Audio)
- **Tier:** A | **Domain:** ai-swarms | **Coverage:** Implemented | **Track:** sim-core
- **Foundry Status:** Foundry Compatible
- **Target Platforms:** foundry, owlbear, standalone
- **Reference Implementation:** `src/core/npcBehaviors.ts`

## Purpose
When an NPC raises alarm or enters combat/chase, pulls eligible allies (`aggressive` or `defensive`) within `alertRadiusTiles` to converge on the threat and mandatorily emits a folder-backed bark line, audio cue (`bark-reinforce`), and floating speech bubble.

## How To Use
Call `triggerProximityAlert()` on guard aggro/alarm transitions and forward emitted bark events to `BarkManager` and the token speech-bubble renderer.

## Overlaps & Distinctions
- **Related / Overlapping IDs:** #137, #138
- **Why They Overlap & How To Use:** Coordinates with #137 NPC postures (ignoring `neutral` NPCs) and shares the non-repeating `BarkManager` shuffle-bag engine with #138 clickable dialog.

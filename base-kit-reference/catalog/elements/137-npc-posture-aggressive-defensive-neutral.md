# #137 — Assign explicit aggressive, defensive cover-seeking, or neutral postures to NPCs

- **Technical Name:** npc-posture (aggressive | defensive | neutral)
- **Tier:** A | **Domain:** ai-swarms | **Coverage:** Implemented | **Track:** sim-core
- **Foundry Status:** Foundry Compatible
- **Target Platforms:** foundry, owlbear, standalone
- **Reference Implementation:** `src/core/npcBehaviors.ts`

## Purpose
Explicit per-NPC posture state: `aggressive` pursues and attacks, `defensive` resolves and paths to the nearest wall/column cover tile blocking threat line-of-sight (`resolveDefensiveCoverPoint`), and `neutral` remains non-hostile and ignores reinforcement pulls.

## How To Use
Set `posture` on every NPC spec and consult `resolveDefensiveCoverPoint(grid, npc, threat)` when defensive NPCs detect danger.

## Overlaps & Distinctions
- **Related / Overlapping IDs:** #136, #138
- **Why They Overlap & How To Use:** Governs how NPCs respond to threats and #136 reinforcement pulls while staying orthogonal to #138 clickable dialog.

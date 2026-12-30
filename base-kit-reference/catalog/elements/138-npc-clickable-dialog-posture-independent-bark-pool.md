# #138 — Trigger posture-independent clickable NPC dialog from a non-repeating bark pool

- **Technical Name:** npc-clickable-dialog (Posture-Independent Click Dialog + Bark Pool)
- **Tier:** B | **Domain:** ui-hud | **Coverage:** Implemented | **Track:** sim-core
- **Foundry Status:** Foundry Compatible
- **Target Platforms:** foundry, owlbear, standalone
- **Reference Implementation:** `src/core/npcBehaviors.ts`

## Purpose
Clicking any NPC configured with a dialog bark pool triggers a non-repeating shuffle-bag line, audio cue (`bark-dialog`), and floating speech bubble above their upright token regardless of combat posture.

## How To Use
Attach `dialogBarks[]` to an NPC and invoke `triggerNpcClickDialog()` when the player clicks within the token hit radius.

## Overlaps & Distinctions
- **Related / Overlapping IDs:** #136, #137
- **Why They Overlap & How To Use:** Uses the same `BarkManager` shuffle-bag cooldown/priority engine as #136 but triggers on direct token click across any #137 posture (`neutral`, `defensive`, or `aggressive`).

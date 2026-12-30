# Base Kit Bark Audio Prep Package

Give this folder and the Base Kit repository to an agent that will author or wire NPC barks. A bark is a short NPC line triggered by gameplay or direct interaction. This package explains the current path from a game event to the selected line, speech bubble, and audio cue.

## Read in this order

| File | Use |
| --- | --- |
| [Base Kit Audio Specification and Policy](base-kit-reference/docs/AUDIO_POLICY.md) | The authoritative asset, cue, fallback, and mastering policy. |
| [Bark authoring and integration](<01 - Bark Authoring and Integration.md>) | How to write a line, prepare a recording, register it, and hook it into the current engine. |
| [Gilded Lock bark inventory](<02 - Gilded Lock Bark Inventory.md>) | The 12 live lines, their triggers, existing cues, and paths for individual recordings. |
| [Verification checklist](<03 - Bark Verification Checklist.md>) | How to prove that the right line, bubble, recording, and gameplay event work together. |

## About the included reference copies

These copies came from Base Kit commit `7aab72db19df85123c4981fcbe94c8400eb95ac4`. Repository-relative paths are preserved under `base-kit-reference/`.

- The [audio and bark proposal](base-kit-reference/docs/planning/BASE_KIT_AUDIO_AND_BARK_ARCHITECTURE_PROPOSAL.md) provides design history. Use the current policy and code for observed behavior. The historical proposal describes some playback and mastering choices that differ from the current engine.
- The [terrain and acoustics architecture](base-kit-reference/docs/planning/TERRAIN_ACOUSTICS_AND_SOUND_BRAIN_ARCHITECTURE.md) explains simulation hearing and gameplay noise. Use it when a bark accompanies a guard alert or another event with a gameplay sound footprint.
- The [audio sources manifest](base-kit-reference/public/audio/SOURCES.md) retains provenance for the existing shared assets. Older workstation paths in it are historical references.
- The catalog specifications for [reinforcement alerts](base-kit-reference/catalog/elements/136-proximity-alert-reinforcement-pull-mandatory-bark.md), [NPC posture](base-kit-reference/catalog/elements/137-npc-posture-aggressive-defensive-neutral.md), and [clickable dialogue](base-kit-reference/catalog/elements/138-npc-clickable-dialog-posture-independent-bark-pool.md) describe the existing gameplay elements.

Open the current repo’s `AGENTS.md` before implementation. This packet is for audio documentation and production prep. The inventory identifies the current synthesized playback and the files to prepare when voice recording is in scope.

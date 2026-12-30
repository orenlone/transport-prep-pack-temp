# Bark authoring and integration

## 1. Put a bark on an existing event

Begin with the event that makes the NPC speak. Examples are a sentry hearing a footstep, calling for reinforcement, panicking, or responding when the player clicks a dialogue NPC. Keep the speaker, audience, and timing in mind. An urgent shout should communicate one thing. A longer spoken tip can use the space available for a dialogue bark. Confirm the text with the game’s writer or use the current authored lines in the inventory.

Treat gameplay sound and audio playback as two connected effects. The simulation decides which guards hear a noise, how far an alert reaches, and what allies do. The bark presentation chooses a line, shows the speech bubble, and plays its registered cue. Reinforcement must continue to work with audio muted or a recording missing. A recording’s gain, pitch, length, or timing does not alter the hearing radius or ally selection.

## 2. Understand the current engine path

| Step | Where it happens |
| --- | --- |
| Define the pool and trigger | `src/games/gilded-lock/sim.ts` for guard pools and state transitions. `src/games/gilded-lock/areas/vault-room/index.ts` for Bram’s dialogue. |
| Select a line | `src/core/audioBarks.ts` checks cooldowns, uses its shuffle bag, and returns an accepted entry, cue, and bubble. |
| Apply associated gameplay | `src/core/npcBehaviors.ts` handles proximity-alert ally selection and clickable NPC dialogue. The game simulation processes its own hearing and guard responses. |
| Emit the cue and display the bubble | The caller emits a headless `sfx` event for the accepted cue. Gilded Lock renders active bubbles above actors in `render.ts`. |
| Resolve and play | `ArcadeShell` passes the cue to `ArcadeAudioEngine`. `src/core/audioCues.ts` selects a registered URL and `src/shell/audio.ts` handles decoding, playback, and synthesis. |

The default global cooldown is **1.1 s**. Per-speaker cooldown is **3.0 s**, or **0.35 s** by default for clickable dialogue. A request can override its per-speaker cooldown. Clickable dialogue and the reinforcement helper bypass the global throttle. The per-speaker cooldown still applies. Within the global window, a normal request needs a higher priority than the previous accepted bark.

| Priority | Categories |
| ---: | --- |
| 4 | `clickable-dialog` |
| 3 | `proximity-alert` |
| 2 | `alert`, `fear` |
| 1 | `defensive`, `suspicious` |
| 0 | `ambient` |

The shuffle bag belongs to the pool ID and avoids an immediate repeat across refills when there are multiple alternatives. Cooldowns belong to the speaker and the manager. An accepted line replaces the same speaker’s current bubble, and the manager keeps at most four active bubbles by default. Simulation time advances their display duration. Gilded Lock updates moving speakers’ bubble positions and resets the manager when it switches areas.

`BarkManager` takes a random stream from its caller. The current Gilded Lock uses the simulation’s `state.rng` at these call sites. When working on deterministic campaign play, supply presentation randomness separately so extra barks or a different shuffle cannot shift gameplay draws. The design allows voice and visual presentation to vary. Seeded presentation can be used when repeatability is useful.

## 3. Prepare the line and recording

1. Keep the pool ID, entry ID, speaker, authored text, and trigger together. Give each pool a stable ID and choose a category appropriate to the event. Do not raise the priority just to make a low-priority voice line more audible.
2. Prepare a recording using the exact approved line as the subtitle. Trim leading silence and preserve a natural tail. Match `durationSec` to the line and its display needs. The default is 2.6 seconds when the entry omits it. Use the current [audio policy](base-kit-reference/docs/AUDIO_POLICY.md) for file format and mastering. The 0.15–0.35-second target is for short UI and foley effects. Dialogue can be longer.
3. Put the game’s voice files under `public/games/<game-id>/audio/barks/<npc-id>/<category>/<clip-id>.mp3`. Keep reusable generic effects in the shared library under `public/audio/`. Record voice asset provenance with the game’s asset notes or sources.
4. For several recorded lines in one pool, use a different `audioCue` for each one, set its `audioFile` metadata when useful, and register the cue URL in the game’s `EXTRA_SFX`. Keep existing registry entries when adding more.

## 4. Register a recording explicitly

For example, once the approved `bram-01.mp3` exists, an entry and its registry row can be wired as follows. The 6.2-second value is the current authored bubble duration. Verify it against the final recording.

```ts
// Vault room bark entry
{
  id: 'bram-01',
  text: 'Psst—stay on the carpets, or hold Shift to hush your boots.',
  audioCue: 'bark-bram-lookout-dialog-01',
  audioFile: 'bram-01.mp3',
  durationSec: 6.2,
}

// Row in src/games/gilded-lock/assets.ts, inside EXTRA_SFX
'bark-bram-lookout-dialog-01': '/games/gilded-lock/audio/barks/bram-lookout/dialog/bram-01.mp3',
```

The Gilded Lock module already passes `EXTRA_SFX` to the shell. The URL starts at `/games/`, because `public/` is the server root for these assets. `audioFolder` and `audioFile` describe the intended storage location. The playback lookup uses `audioCue` to find an explicit URL. Leaving several different lines on the same cue plays the same audio for all of them. For lines still awaiting recordings, retain their existing synthesized cues.

For an existing headless trigger, keep the accepted cue and bubble paired. The game emits `type: 'sfx'` only when the manager returns an accepted cue. The shell owns fetch and playback. Avoid browser audio or file-loading logic inside `sim.ts` or the bark manager.

## 5. Check recorded playback and the mix

URL precedence is per-game `audioOverrides`, per-game `extraSfx`, then the shared SFX registry. The engine uses a synth when a registered file fails or there is no matching recording. Try the actual event in play so you can distinguish hearing a recording from hearing its placeholder. Keep the speech bubble readable with audio muted.

Current `bark-*` synth fallbacks duck the ambient bed. Recorded buffers go through a separate SFX path and currently do not trigger that same ducking. A newer bark can replace a speaker’s bubble while its earlier recording is still playing. Check recorded dialogue against the ambience at normal player volume, including rapid clicks and another NPC speaking nearby. The ordinary SFX path also applies pitch jitter unless the caller passes `pitchJitter: 0`. If the recording needs exact voice pitch, use that existing per-event option and verify the result in play.

The existing Base Kit uses the same headless bark contract when preparing for Foundry or other hosts. A new host can provide its own playback and bubble rendering while consuming the same simulation data.

# Bark verification checklist

Use this checklist when an agent adds a recording, changes a pool, or wires a new trigger. The completion evidence is the actual gameplay event producing the intended voice and speech bubble, with the game’s existing behavior intact.

## Asset and cue review

- [ ] Verify the speaker, pool, entry ID, condition, and approved subtitle.
- [ ] Verify that each distinct recorded line uses a unique `audioCue` and that its `EXTRA_SFX` URL resolves to a real, decodable file with the correct path and filename case.
- [ ] Check that unrecorded entries keep an appropriate synth cue and that unrelated shared registrations still resolve.
- [ ] Compare the recording’s spoken words and length to the subtitle and bubble duration. Check levels and any intended pitch variation against the current audio policy.

## Headless behavior

- [ ] Use the existing coverage in `tests/phase2.test.ts` for shuffle bags, cooldowns, priority, proximity-alert ally pulls, clickable dialogue, and Gilded Lock integration. Extend a test only for the behavior the change needs to preserve.
- [ ] Confirm an accepted entry returns the corresponding text and cue and that one event plays that cue. Check a suppressed request for duplicate audio or speech bubbles.
- [ ] Confirm a multi-line pool does not immediately repeat after a refill. Direct dialogue and reinforcement can bypass the global cooldown while still honoring the speaker cooldown.
- [ ] Verify guard hearing, reinforcement eligibility, and Fear Scroll behavior independently of clip playback. If the game uses separated RNG streams, extra voice selections leave its gameplay draws unchanged.

## Browser walkthrough

1. Click Bram, hear the expected line, and check the floating text. Wait for the speaker cooldown and trigger another line. If testing recordings, verify which URL was requested and listen for the actual words.
2. Make a guard suspicious and trigger a reinforcement alert. Verify the corresponding cues and subtitles, the guards’ response, and the behavior while game audio is muted.
3. If the change touches fear, trigger the Fear Scroll and observe the guard’s fear line and panic behavior. Watch the bubble follow the moving speaker and expire. Change areas and confirm the old bubble clears.
4. Listen with normal ambience. Test the current synth and recorded paths where applicable. If the task changes ducking or playback, verify that the ambience level recovers and that repeated barks remain intelligible.
5. Check the browser console and Network panel for missing files, decode errors, or unexpected fallback. Confirm the game continues and the bubble still shows when media playback is unavailable.

For an engine change, run the Base Kit checks `npm run test`, `npm run lint`, and `npm run build`. Use `npm run dev` for the live walkthrough. Report the exact pools and cue IDs changed, the events you triggered in the browser, and any remaining placeholder recordings.

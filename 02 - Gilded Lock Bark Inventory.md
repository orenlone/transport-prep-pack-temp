# Gilded Lock bark inventory

The current Vault content has **four authored pools and 12 lines**. Gilded Lock’s `EXTRA_SFX` registry is empty in the reference checkout, so these entries currently play their built-in synthesized cues. The folder and filename suggestions below are the recording targets for future per-line registration.

| Speaker and trigger | Pool ID | Category | Existing cue | Authored bubble duration |
| --- | --- | --- | --- | ---: |
| Vault Sentry calls nearby allies | `vault-sentry-reinforce` | `proximity-alert` | `bark-reinforce` | 2.6 s |
| Vault Sentry begins investigating | `vault-sentry-suspicious` | `suspicious` | `bark-alert` | 2.1 s |
| Vault Sentry enters fear | `vault-sentry-fear` | `fear` | `bark-alert` | 2.2 s |
| Player clicks Bram the Look-Out | `bram-lookout-dialog` | `clickable-dialog` | `bark-dialog` | 6.0–6.4 s |

## Voice lines and targets

The paths are relative to `public/games/gilded-lock/audio/barks/`. Preserve each entry ID and keep its on-screen subtitle synchronized with the final recording.

| Entry ID | Current subtitle | Recording path |
| --- | --- | --- |
| `reinf-01` | Intruder! Guards, to my position! | `vault-sentry/reinforce/reinf-01.mp3` |
| `reinf-02` | Thief in the gallery! Cut off the lane! | `vault-sentry/reinforce/reinf-02.mp3` |
| `reinf-03` | Sound the watch—all sentries converge! | `vault-sentry/reinforce/reinf-03.mp3` |
| `susp-01` | Hold... did you hear that? | `vault-sentry/suspicious/susp-01.mp3` |
| `susp-02` | Who goes there? Show yourself! | `vault-sentry/suspicious/susp-02.mp3` |
| `susp-03` | Footsteps on the stone... | `vault-sentry/suspicious/susp-03.mp3` |
| `fear-01` | Get it away from me! | `vault-sentry/fear/fear-01.mp3` |
| `fear-02` | Fall back! Fall back! | `vault-sentry/fear/fear-02.mp3` |
| `bram-01` | Psst—stay on the carpets, or hold Shift to hush your boots. | `bram-lookout/dialog/bram-01.mp3` |
| `bram-02` | Swap to Deadly Darts up top if you want a quiet shot down the hall. | `bram-lookout/dialog/bram-02.mp3` |
| `bram-03` | Word is there is a hidden seam in the south Vault partition wall... | `bram-lookout/dialog/bram-03.mp3` |
| `bram-04` | Careful—if one sentry shouts, nearby guards will come running! | `bram-lookout/dialog/bram-04.mp3` |

For individual recordings, choose unique cue IDs such as `bark-vault-sentry-reinf-01`, `bark-vault-sentry-susp-01`, `bark-vault-sentry-fear-01`, and `bark-bram-lookout-dialog-01`. The pool and entry already identify the line. Register each ID against the corresponding real file before changing the entry’s cue.

## Where the inventory lives in code

- `src/games/gilded-lock/sim.ts` contains the reinforcement, suspicion, and fear pools and their guard transitions.
- `src/games/gilded-lock/areas/vault-room/index.ts` contains Bram’s clickable dialogue pool and line metadata.
- `src/games/gilded-lock/assets.ts` is the game’s cue-to-file registry. The game module passes it to the shell.
- `src/games/gilded-lock/powerups.ts` and the simulation implement Fear Scroll effects and panic waves. The fear voice lines are presentation for that behavior. The underlying panic and hearing rules remain game logic.

The generic shared cue `guard-alert` is separate from the synthesized `bark-alert` cue in the suspicion and fear pools. Use the entry’s current `audioCue` when tracing the voice line.

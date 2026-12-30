# Audio Sources Manifest

All 31 newly sourced assets are organized in individual subfolders named after each requested sound slug under `C:\Work\__Arcade-Javacript-Project__\audio\`. The 6 pre-existing `step-stone` files remain untouched in the `audio\` root.

- **SFX format:** 48 kHz stereo MP3 (192 kbps); quiet clips peak-normalized to approximately `-1.0 dB` (no ElevenLabs generation credits were spent — all ElevenLabs assets were downloaded from the free Explore catalog).
- **Ambient loop format:** 48 kHz stereo Vorbis `.ogg` (`-q:a 5`), 30–60 s seamless crossfade-wrapped loops, constant-gain normalized to **-22.0 LUFS ± 0.5 LU** with a `-2 dB` limiter so gameplay SFX stay sharp on top.

## Pre-Existing Files (`step-stone`, untouched in `audio\` root)

| Slug | Files | Source |
| --- | --- | --- |
| `step-stone` | `FEETHmn-Realistic_human_foot-Elevenlabs.mp3` (15.02 s) / `.wav` (15.00 s), `FEETHmn-Slow_single_footstep-Elevenlabs.mp3` (10.03 s) / `.wav` (10.00 s), `FOLYMisc-Gentle_footsteps_on_-Elevenlabs.mp3` (10.03 s) / `.wav` (10.00 s) | Pre-existing user ElevenLabs files |

## Sound Effects (23 folders, `<slug>\<slug>.mp3`)

| Category | Slug | Output | Source | Original Path / ElevenLabs ID & Description | Duration | Size | Mean / Peak |
| --- | --- | --- | --- | --- | ---: | ---: | --- |
| Movement & Stealth | `step-carpet` | `step-carpet\step-carpet.mp3` | ElevenLabs Explore | `VCex1xtBRVvTzKFQqm7m` — "single soft muffled footstep on thick carpet, close, dry, no music" (norm +12.70 dB) | 1.03 s | 24.8 KB | -23.7 / -1.3 dB |
| Movement & Stealth | `step-mud` | `step-mud\step-mud.mp3` | `C:\Work\Audio_SFX` | `Ultimate SFX\Ultimate Footstep Sounds\MUD\Mud footsteps 1.wav` | 0.43 s | 10.9 KB | -23.0 / -1.6 dB |
| Movement & Stealth | `pebble-clink` | `pebble-clink\pebble-clink.mp3` | ElevenLabs Explore | `03bhNmg1k3EWmAZVBUQs` — "a single small pebble dropping onto a stone floor, one crisp tok, very short, no echo" (norm +14.90 dB) | 0.53 s | 13.0 KB | -30.1 / -1.3 dB |
| Combat & Impact | `turret-fire` | `turret-fire\turret-fire.mp3` | `C:\Work\Audio_SFX` | `Ultimate SFX\Sci FI Sounds Pro\Sci Fi Machine Gun\Sci Fi Machine Gun 8.wav` | 0.46 s | 11.4 KB | -25.7 / -5.1 dB |
| Combat & Impact | `bullet-hit` | `bullet-hit\bullet-hit.mp3` | `C:\Work\Audio_SFX` | `Ultimate SFX\Bullet Impacts & Flybys\Body Armor\Body Armor 1.wav` | 0.24 s | 6.4 KB | -23.6 / -2.1 dB |
| Combat & Impact | `rock-ricochet` | `rock-ricochet\rock-ricochet.mp3` | ElevenLabs Explore | `fFvMwglujsIpeGmbe18j` — "Single bullet ricochet off sandstone rock, sharp crack with chips of stone scattering, short, close, dry, no echo" (norm +13.40 dB) | 0.65 s | 15.8 KB | -34.5 / -1.3 dB |
| Combat & Impact | `dagger-swing` | `dagger-swing\dagger-swing.mp3` | `C:\Work\Audio_SFX` | `Ultimate SFX\Sword Sounds Pro\Dagger Wooshes\Dagger woosh 1.wav` (norm +8.60 dB) | 0.55 s | 13.7 KB | -19.7 / -1.2 dB |
| Combat & Impact | `backstab-crit` | `backstab-crit\backstab-crit.mp3` | ElevenLabs Explore | `nPa2Amc7wXO9fRfC62eS` — "Stealth dagger backstab critical hit. Deep stab impact, muffled body thud, low bass accent, dark fantasy realism, muted tone" | 2.04 s | 48.4 KB | -17.2 / 0.0 dB |
| Combat & Impact | `player-hurt` | `player-hurt\player-hurt.mp3` | ElevenLabs Explore | `GONsIA4wSPN5cKROHDeF` — "Short sharp male pain grunt, adult man hit in the chest, sudden 'ugh' with a quick exhale, close-mic, dry, video game hurt sound" | 1.03 s | 24.8 KB | -27.2 / -7.5 dB |
| Telegraphs & AI | `guard-alert` | `guard-alert\guard-alert.mp3` | ElevenLabs Explore | `0W3dwYOXNXY9FmqI8bCw` — "An aggressive male alert bark: one short sharp wordless shout from a guard who has just spotted an intruder, like a hard 'hey!'" | 2.04 s | 48.4 KB | -17.6 / 0.0 dB |
| Telegraphs & AI | `guard-curious` | `guard-curious\guard-curious.mp3` | ElevenLabs Explore | `G8KF8lGjQQ5yaqg7gUw4` — "Soft curious suspicion cue for a stealth game guard: two gentle rising notes on muted marimba with a soft airy synth, like a puzzled 'hm?'" (norm +13.80 dB) | 1.03 s | 24.8 KB | -15.4 / -1.2 dB |
| Telegraphs & AI | `lockon-charge` | `lockon-charge\lockon-charge.mp3` | ElevenLabs Explore | `URqSimtYBJF0p8aLxzBD` — "military targeting lock-on warning, fast rising electronic beeps ending in one solid tone, clean, no music" | 1.22 s | 29.3 KB | -12.1 / -1.5 dB |
| Telegraphs & AI | `ghost-wake` | `ghost-wake\ghost-wake.mp3` | ElevenLabs Explore | `PFsHFtjBomWj0Izr5x0U` — "Subtle psychological horror apparition sting, sudden cold eerie breath of wind with soft dissonant high string harmonic shiver and faint dark sub swell" (norm +16.20 dB) | 1.51 s | 36.0 KB | -23.1 / -2.1 dB |
| World & Objectives | `pickup-loot` | `pickup-loot\pickup-loot.mp3` | `C:\Work\Audio_SFX` | `SFX Licensed\Humble Bundle FX\V1.0\Items & Collectables\Coins (15).wav` (norm +8.70 dB) | 0.38 s | 9.6 KB | -25.1 / -1.9 dB |
| World & Objectives | `gate-unlock` | `gate-unlock\gate-unlock.mp3` | ElevenLabs Explore | `vFkOyaULT0Xurfg9nDQq` — "A heavy iron castle gate latch unlocks. One sharp metallic click, a short gritty scrape as the thick bolt slides free, then a small clack as it stops" | 1.03 s | 24.8 KB | -25.8 / -1.8 dB |
| World & Objectives | `wall-break` | `wall-break\wall-break.mp3` | `C:\Work\Audio_SFX` | `SFX Licensed\Humble Bundle FX\RPG Sound Effects Bundle\Rock Smash.wav` | 1.10 s | 26.5 KB | -25.4 / -0.8 dB |
| World & Objectives | `radar-shield-ping` | `radar-shield-ping\radar-shield-ping.mp3` | ElevenLabs Explore | `RaorghUh66yvLeMf66Jp` — "UI sound, sonar ping, submarine radar, searching signal, soft beep with reverb, spacious, minimal, sci-fi interface" (norm +12.00 dB) | 1.03 s | 24.8 KB | -20.3 / -1.2 dB |
| Arcade UI & Rhythm | `ui-click` | `ui-click\ui-click.mp3` | `C:\Work\Audio_SFX` | `Ultimate SFX\Ui & Item Sounds - HD Remake\Click sound 1.wav` (norm +5.80 dB) | 0.36 s | 9.0 KB | -30.9 / -1.3 dB |
| Arcade UI & Rhythm | `wave-clear` | `wave-clear\wave-clear.mp3` | `C:\Work\Audio_SFX` | `SFX Licensed\Humble Bundle FX\RPG Sound Effects Bundle\Achievement Ding.wav` (norm +5.10 dB) | 1.13 s | 27.1 KB | -15.3 / -1.3 dB |
| Arcade UI & Rhythm | `run-win` | `run-win\run-win.mp3` | `C:\Work\Audio_SFX` | `Ultimate SFX\Ui & Item Sounds - HD Remake\Win sound 11.wav` (norm +9.00 dB) | 1.90 s | 45.0 KB | -21.9 / -1.3 dB |
| Arcade UI & Rhythm | `run-fail` | `run-fail\run-fail.mp3` | `C:\Work\Audio_SFX` | `Ultimate SFX\Ui & Item Sounds - HD Remake\Lost sound 1.wav` (norm +11.10 dB) | 1.80 s | 42.8 KB | -20.0 / -1.3 dB |
| Arcade UI & Rhythm | `beat-perfect` | `beat-perfect\beat-perfect.mp3` | `C:\Work\Audio_SFX` | `SFX Licensed\Humble Bundle FX\TomWinandySFX_UI_ScifiTech_Confirm_05.wav` | 0.17 s | 4.5 KB | -18.9 / -0.4 dB |
| Arcade UI & Rhythm | `beat-miss` | `beat-miss\beat-miss.mp3` | `C:\Work\Audio_SFX` | `SFX Licensed\Humble Bundle FX\TomWinandySFX_UI_ScifiTech_Cancel_03.wav` | 0.19 s | 5.1 KB | -22.3 / -1.1 dB |

## Seamless Ambient Loops (8 folders, `<slug>\<slug>.ogg`)

All loops were built with equal-power (`qsin`) tail-to-head `acrossfade` wrapping so the end connects seamlessly back to the start, then adjusted with constant linear gain + `-2 dB` limiter to preserve seamlessness at the wrap point.

| Type / Game | Slug | Output | Source | Original Path / ElevenLabs ID & Notes | Duration | Size | Integrated / Peak |
| --- | --- | --- | --- | --- | ---: | ---: | --- |
| The Gilded Lock | `amb-vault-gallery` | `amb-vault-gallery\amb-vault-gallery.ogg` | ElevenLabs Explore | `M152qdW72Zxz00ODwZNi` — "dark medieval dungeon title-screen ambience, deep stone room tone, low haunted hum, distant torch crackle, cold air moving through corridors" (30.02 s tiled 2× with 2.0 s crossfade + 2.0 s wrap; gain +19.90 dB) | 54.0 s | 870.0 KB | -22.1 LUFS / -5.5 dBFS |
| Briarwatch Outpost | `amb-outpost-wind` | `amb-outpost-wind\amb-outpost-wind.ogg` | `C:\Work\Audio_SFX` | `Soundly-Ambience\Soundly-Ambience\Bushland - 5 Channel\Ambience, Grassland, Australia, Shrubs, Wind, Vegetation Movement 02 SND47261.wav` (5ch downmixed to stereo; 2.0 s wrap; gain +15.40 dB) | 60.0 s | 1178.8 KB | -22.4 LUFS / -5.1 dBFS |
| Reedwater Run | `amb-marsh-night` | `amb-marsh-night\amb-marsh-night.ogg` | `C:\Work\Audio_SFX` | `Soundly\Soundly\Swamp\Ambience, Swamp, Water Splash, Crickets, Close Frog Calls 02 SND4897.wav` (2.0 s wrap; gain +3.10 dB) | 60.0 s | 1172.8 KB | -22.5 LUFS / -1.7 dBFS |
| The Hollow Gate | `amb-catacomb-drone` | `amb-catacomb-drone\amb-catacomb-drone.ogg` | `C:\Work\Audio_SFX` | `Soundly-Ambience\Soundly-Ambience\Tunnel Ambience\Ambience, Underground, Tunnel, Distant Rumble, Perspective, Water Dripping 01 SND71012.wav` (2.0 s wrap; gain +5.40 dB) | 56.0 s | 1105.7 KB | -22.3 LUFS / -1.9 dBFS |
| Relay Siege | `amb-relay-hum` | `amb-relay-hum\amb-relay-hum.ogg` | `C:\Work\Audio_SFX` | `Soundly-Ambience\Soundly-Ambience\Ambience, Designed, Energy, Electricity, Hum, Rumble 03 SND67674.wav` (2.0 s wrap; gain +0.90 dB) | 60.0 s | 603.2 KB | -22.0 LUFS / -9.3 dBFS |
| Signal Runner | `amb-course-breeze` | `amb-course-breeze\amb-course-breeze.ogg` | `C:\Work\Audio_SFX` | `Soundly\Soundly\Room Tone\Ambience, Room Tone, Ventilation, Dark, Light Activity 01 SND0339.wav` (2.0 s wrap; gain +5.00 dB) | 60.0 s | 1135.8 KB | -22.0 LUFS / -6.4 dBFS |
| Dynamic Layer | `amb-tension-pulse` | `amb-tension-pulse\amb-tension-pulse.ogg` | `C:\Work\Audio_SFX` | `Soundly\Soundly\Drone Ambience\Designed, Rumble, Drone, Bass, Pulse, Low Rumble 01 SND44956.wav` (1.8 s wrap; gain +0.60 dB) | 30.0 s | 269.4 KB | -21.9 LUFS / -10.2 dBFS |
| Dynamic Layer | `amb-weather-rain` | `amb-weather-rain\amb-weather-rain.ogg` | `C:\Work\Audio_SFX` | `SFX Licensed\Collected (legal) SFX Production Storage\Rain\ftus_rain_soft_vietnam.wav` (2.0 s wrap; gain +3.00 dB) | 60.0 s | 1214.7 KB | -22.4 LUFS / -2.1 dBFS |

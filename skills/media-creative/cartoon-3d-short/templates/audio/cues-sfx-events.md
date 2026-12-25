# The Bridge That Fell for a Song - SFX events

All 358 SFX events for the final mix (48 kHz, 67.500 s). Each event row gives #, time, frame (time x 30 fps), cue, description, naive LU, applied LU, mix LUFS and pan. The level convention and key beats are in `cues.md` in this folder. The exact rows are kept verbatim in the four detail files listed at the end, split by story phase; this file is the index to them.

## Repeated cues

These 14 cues account for 336 of the 358 events. Applied LU and pan vary per row (camera distance, bounce amplitude, arc, position); the ranges below are the full span in the table.

| cue | count | time s | naive LU | applied LU | pan | pattern |
|---|---|---|---|---|---|---|
| `stroll_step` | 147 | 62.021-67.413 | -9 | -25.0 to -20.9 | -0.38 to +0.64 | tourist footsteps, out of step: 24 strollers, own pace each |
| `stomp` | 78 | 0.000-57.500 | -8 | -27.0 to -11.5 | +0.00 | 74 boots in step every 0.5 s, 0.0-34.5 s and again 54.0-57.5 s; shot, camera distance and stomp multiplier per row |
| `deck_flex` | 56 | 0.000-57.500 | -10 | -29.7 to -17.1 | +0.00 | deck flex whump + plank creak + hangers on the footfalls 0.0-4.0 s, 15.5-34.5 s and 54.0-57.5 s (none 4.5-15.0 s); bounce amplitude per row: 0.34-0.49 in the hook, 0.02 at 15.5 s rising to 0.54 at 34.5 s, 0.16-0.24 in the golden march return |
| `whoosh_cam` | 14 | 1.600-65.400 | -12 / -11 | -18.0 to -17.0 | +0.00 | camera moves; applied -18.0 for the two hook push-ins (1.600, 2.933 s), -17.0 for the rest |
| `swing_squeak` | 9 | 47.628-53.828 | -12 | -25.4 to -18.0 | +0.15 | swing hanger squeak, forward and back, growing as the arc widens from 6 to 50 degrees |
| `whoosh_xfade` | 5 | 43.433-62.100 | -12 | -18.0 | +0.00 | place/time crossfades at 43.433, 47.033, 54.000, 57.833 and 62.100 s |
| `sway_creak` | 5 | 43.757-46.614 | -12 | -18.0 | -0.20 / +0.20 | the bridge sways by itself (0.7 Hz): long soft creak at each extreme, pan alternating |
| `bolt_strain` | 4 | 33.000-34.500 | -12 to -9 | -18.0 to -15.0 | -0.15 | bolt jerks with each footfall, metal strain creak 1/4 to 4/4 (close-up), escalating |
| `swing_push` | 4 | 48.790-53.440 | -14 | -20.0 | +0.10 | pushes 1/4 to 4/4: hands on the back + chain jingle |
| `bolt_tick` | 3 | 34.310-34.570 | -14 | -20.0 | -0.15 | metal fatigue ticks at 34.310, 34.470 and 34.570 s |
| `groans` | 3 | 40.420-42.700 | -12 / -18 | -24.0 to -18.0 | +0.00 | hurt soldiers sitting in the shallows: 'ugh' / 'ow' groans |
| `hammer_swish` | 3 | 59.700-61.600 | -20 | -26.0 | +0.30 | hammer swing before each blow |
| `hammer` | 3 | 59.790-61.690 | -5 / -4 | -11.0 to -10.0 | +0.30 | hammer blows 1/3 to 3/3 nailing the sign: steel 'tink' + board 'thock' + post |
| `bolt_land` | 2 | 35.550-35.670 | -16 | -22.0 | -0.50 / +0.10 | bolt halves land on the bank: tink, tink-tink |

## Beds and one-off cues

The other 22 events occur once each. The five integrated beds are `amb_day` (#1, 0.000 s, shots 1-8), `amb_water` (#150, 36.950 s, shots 9-10), `amb_golden` (#159, 43.300 s, shots 11-13), `amb_bank` (#198, 57.700 s, shot 14) and `amb_town` (#207, 61.950 s, shot 15). The one-off effects, in order, are `chain_groan_hook`, `crowd_murmur`, `flash_whoosh`, `crowd_cheer`, `bounce_first`, `chain_groan`, `chain_groan_swell`, `bolt_snap`, `chain_whip`, `column_halt`, `timber_tear`, `fall_air`, `splash_big`, `wood_crack`, `oofs`, `debris` and `town_murmur`; their exact times, levels and pans are in the detail files, and the key beats among them are described in `cues.md`. `bolt_snap` at 34.620 s is the loudest event in the mix (applied -6.0 LU, mix -21.4 LUFS).

## Detail Files
- `~/workspace/custom-skills/cartoon-3d-short/templates/audio/cues-sfx-events-01-hook-to-whistle.md` - events 1-108 verbatim (0.000-28.500 s: hook, town, march, bounce, whistle and the groan lead-in). Open it with `muse.read` when you need one of those events' exact time, frame, level or pan, or to re-place or re-level a single stomp or deck flex before the groan.
- `~/workspace/custom-skills/cartoon-3d-short/templates/audio/cues-sfx-events-02-groan-snap-to-sign.md` - events 109-208 verbatim (28.900-62.000 s: chain groan, bolt snap, fall, water, sway, swing, golden march, sign, town murmur). Open it with `muse.read` when you need one of those events' exact time, frame, level or pan.
- `~/workspace/custom-skills/cartoon-3d-short/templates/audio/cues-sfx-events-03-tourists-start.md` - events 209-300 verbatim (62.021-65.400 s: tourists' out-of-step footsteps, plus the 62.100 s crossfade and the 63.500 and 65.400 s camera whooshes). Open it with `muse.read` when you need one of those footsteps' exact time, level or pan.
- `~/workspace/custom-skills/cartoon-3d-short/templates/audio/cues-sfx-events-04-tourists-end.md` - events 301-358 verbatim (65.441-67.413 s: the last tourists' footsteps). Open it with `muse.read` when you need one of those footsteps' exact time, level or pan.

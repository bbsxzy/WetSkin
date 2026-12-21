# WetSkin beta testing and compatibility

[Install WetSkin](README.md#install) · [Report a problem](https://github.com/bbsxzy/WetSkin/issues/new?template=bug.md) · [Share a test result](https://github.com/bbsxzy/WetSkin/issues/new?template=compatibility.md)

## Before you start

Use one copy of WetSkin, Dalamud API 15 and a dedicated individual Penumbra collection. Keep appearance sync paused throughout RC17 testing. A synced viewer previously saw missing clothing. The cause is unresolved. RC17 does not transmit wetness to another client.

Run `/wetskin wizard` outside combat and GPose, then `/wetskin auto`. Keep the same camera angle, lighting and outfit for the dry and wet comparisons. Record the exact build, rendering mode and redraw mode.

## Compatibility tracker

These are the starting results for **v0.70.17 RC17**. Offline checks cover selection, simulation or texture data. The last column needs visible results from the game. A high meter alone cannot confirm that a particular material changed.

| Test | Setup | Offline evidence | RC17 in game |
| --- | --- | --- | --- |
| B1 | Vanilla male and female | Synthetic identity and selection tests | Pending |
| B2 | Bibo+ and custom female face | Profile matching and face selection | Pending |
| B3 | TBSE, IVCS-X and custom male face | Split masks and auxiliary face maps | Pending |
| B4 | HR3 and Roe | Optional body pack matching with synthetic textures | Pending |
| H1 | Vanilla and modded hair | Strand shading and dry restoration | Pending |
| C1 | Summer Breeze shorts | Six texture variants darkened | Pending |
| C2 | Ripped pants, accessory socks and boots | Legacy colour selection and channel checks | Pending |
| D1 | Hybrid and Surface only | Contact, release and overlay guards | Pending |
| P1 | GPose, with and without GShade | Pose and projection tests | Pending |
| R1 | Redraws, recovery and long sessions | Cache, ownership and cooldown tests | Pending |

[View submitted test results](https://github.com/bbsxzy/WetSkin/issues?q=is%3Aissue%20%22%5BCompatibility%5D%22%20in%3Atitle). Use one report per setup. Record **Pass**, **Partial**, **Fail** or **Untested** for each ID. Maintainers can replace Pending with a linked issue after reviewing the build and reproduction steps. Keep mixed results visible and retest changed surfaces on the next build.

## Five-minute test

1. Start dry. Enter water up to the waist, then immerse fully. Compare the face, hair, body and each garment with the dry view. Leave the water and watch them dry.
2. Change outfits A → B → A while wet. Record the number of redraws and seconds until the returning garment changes visibly. Check the other outfit for lingering wetness.
3. Open `/wetskin drips`. In Hybrid mode, watch the fingers and hair tips during movement. Switch to Surface only while drops are falling. Projected effects should disappear while wet materials remain.
4. Enter GPose, change the pose and leave. Check that gameplay updates resume. Change zones and inspect the active outfit again.
5. Run `/wetskin off` and check that the original dry appearance returns. If clothing disappears, stop the test, keep sync paused and restart with the plugin disabled.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Face stays dry | Open `/wetskin compatibility` and recheck after the model loads. Include the face selection and mask lines in a report. |
| Clothing waits for a reload | Check Appearance → Hair and clothing. Allow a natural reload or choose Redraw once when safe. Changing outfits cancels a queued manual request. |
| Meter rises but fabric looks dry | Expand Outfit diagnostics in Advanced mode. Note the slot and whether the colour texture is bound. Compare under identical light. |
| A replaced mod still looks wrong | Try Refresh source textures after the outfit settles. The fast cache uses file metadata. |
| Stutter or memory growth | Compare the same scene with WetSkin disabled, dry and wet. Repeat after 30 minutes. Record FPS, frame time, memory, crowd level and transfer rate if available. |

Use `/wetskin report` while the issue is visible. Review the text before posting. Omit names, local paths, IDs and pair codes. Never attach private textures, mod archives or full logs.

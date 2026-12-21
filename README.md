# <img src="./icon.png" width="56" height="56" align="absmiddle" alt=""> WetSkin

**Public beta · v0.69.0 RC1 · by bbsxzy**  
WetSkin simulates wet skin, hair and clothing in FFXIV. Test how rain, immersion and movement affect water trails, droplets and drying.

## Install

Use a compatible Dalamud API 15 build and Penumbra. Back up your settings. Disable any development copy of WetSkin first.

1. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**.
2. Paste the URL below, press **+**, enable the entry and save.
3. Open `/xlplugins`, search for **WetSkin** by **bbsxzy** and install. This feed delivers beta builds.
4. Assign your character a dedicated individual Penumbra collection. Load your usual dry appearance outside combat and GPose.
5. Run `/wetskin wizard`. Check detected surfaces, generate local profiles and allow setup to finish. A setup redraw may be needed. Run `/wetskin auto` to start automatic wetness.

```text
https://raw.githubusercontent.com/bbsxzy/WetSkin/main/repo.json
```

No third-party textures, sculpts or personal profiles are included. Compatibility varies by material and UV layout. If a surface is missing, check `/wetskin compatibility` before retrying.

## Test the beta

[View the latest builds](https://github.com/bbsxzy/WetSkin/releases) · [Submit a beta report](https://github.com/bbsxzy/WetSkin/issues/new?template=bug.md)

- Start dry. Walk into shallow water, sit, stand and walk out. Watch the waterline and gradual drying.
- Try rain and perspiration. Check for striped hair, square fabric patches, neck seams or dark facial areas.
- Change outfits while wet. Check each garment, then teleport and repeat. Watch for unexpected redraws and missing clothing.
- Rotate the camera around fingertips and hair ends. Look for floating droplets. Enter and exit GPose and check that normal updates resume.
- Compare FPS and memory in the same scene before and after extended use.

## Known Issues

**Appearance sync.** A synced viewer reported seeing a character without clothing. The cause is still unknown. Pause Lightless, pSync and other appearance sync tools before setup and keep them paused throughout testing.

## Stop and report

Run `/wetskin off`, wait for cleanup and verify the dry appearance. Disable or uninstall WetSkin in `/xlplugins`. Remove the custom repository to stop receiving this feed. If anything is missing, keep sync paused and restart with WetSkin disabled.

[Open an issue](https://github.com/bbsxzy/WetSkin/issues/new) with your version, affected surface, steps, expected and actual results, and whether turning WetSkin off restored the appearance. Reports are public. Remove character names, paths and identifiers. Never upload private mods, profiles or full logs.

---

*WetSkin is unofficial. [Square Enix prohibits third-party tools](https://na.finalfantasyxiv.com/lodestone/topics/detail/36c4d699763603fadd2e61482b0c5d56cb2e4547). Using WetSkin may put your account at risk.*

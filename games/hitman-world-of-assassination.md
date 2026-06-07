# Hitman World of Assassination HDR / SDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Recommended mode: SDR-first

## Recommendation
Use SDR on PS5.

Hitman World of Assassination / Hitman 3 has a problematic native HDR implementation: raised blacks, washed-out gamma, inconsistent brightness behavior, and no reliable console-side fix. KoKlusz explicitly recommends RenoDX on PC and says that on console it is not worth fighting with the native HDR.

## LG C5 SDR Settings
- Picture Mode: Game Optimizer / SDR Game
- OLED Pixel Brightness: 35-50 in a dark room
- OLED Pixel Brightness: 60-80 in a bright room
- Gamma: BT.1886 or 2.2
- Black Level / Video Range: Auto
- Color Gamut: Auto
- Dynamic Contrast: Off
- Peak Brightness: Off / Low
- VRR: On
- ALLM: On

## PS5 Pro SDR Setup
- HDR: On When Supported
- RGB Range: Automatic
- 4K Transfer Rate: Automatic
- Deep Color Output: Automatic

## In-Game SDR
- HDR: Off
- Gamma Correction: 1.00

If the image looks too lifted, try:

- Gamma Correction: 0.90

Do not use TV-side black crush to hide the game's HDR problems. In SDR, keep black level matching on Auto and adjust only the in-game gamma if needed.

## HDR Alternative
Only use this if you specifically want to test the HDR mode.

### LG C5 HDR Settings
- Game Optimizer: On
- Dynamic Tone Mapping: HGiG
- Peak Brightness: High
- Energy Saving: Off
- VRR: On
- ALLM: On
- Video Range / Black Level: Auto

### PS5 Pro HDR Calibration
- Screen 1: +15 clicks from minimum
- Screen 2: +15 clicks from minimum
- Screen 3: 0 clicks / minimum

### In-Game HDR
- HDR: On
- Max Intensity: 800
- Gamma Correction: 1.00

If the HDR image is too gray or washed out:

- Gamma Correction: 0.90

If your in-game calibration pattern disappears slightly above or below 800, prioritize the pattern on your LG C5 in HGiG mode. The target for the 42-inch C5 is roughly 750-850 nits, so 800 is the safest starting point.

## DTM Alternative
If HGiG HDR looks too dim but you still want HDR:

- LG C5 Dynamic Tone Mapping: On
- PS5 HDR Calibration: +25 / +25 / 0
- In-game Max Intensity: leave around 800 first
- Gamma Correction: 0.90-1.00

This is less accurate and does not fix the game's raised-black/gamma issues; it only gives a brighter presentation.

## PC Note
On PC, the better HDR route is RenoDX, not the native HDR mode. RenoDX can correct the presentation in ways that are not available on PS5.

For native PC HDR, KoKlusz notes:

- HDR is available only in fullscreen windowed mode.
- The game ignores peak brightness from EDID / OS calibration.
- There may be an sRGB / gamma 2.2 EOTF mismatch.
- UI brightness is locked around 250 nits.

## Notes
The HDRGamer Hitman 3 page confirms problems with black level and actual brightness values, and suggests either adjusting TV black level or switching to SDR. For an OLED, SDR is the cleaner recommendation because lowering TV black level to compensate can crush shadow detail globally.

ResetEra HDR analysis discussion also reports that the Hitman 3 levels can have a raised black / gray veil, while some Hitman 1 and Hitman 2 content inside the same package can look better. This means HDR quality can vary by location and mission.

## Sources
- [KoKlusz / HDR-Gaming-Database: Hitman World of Assassination PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/92)
- [HDRGamer: Hitman 3 - PS5 HDR Settings](https://www.hdrgamer.com/2022/01/hitman-3-ps5-hdr-peak-brightness-table.html)
- [Creepy's HDR Guides: Hitman 3 / World of Assassination RenoDX](https://www.hdrmods.com/Hitman3)
- [HDRGamer: PS5 System HDR Settings](https://www.hdrgamer.com/2022/01/ps5-system-hdr-peak-brightness-table.html)
- [HDRGamer: FAQ About TV Settings for HDR Gaming](https://www.hdrgamer.com/2022/11/faq-about-tv-settings-for-hdr-gaming.html)
- [ResetEra: HDR games analysed, Hitman 3 discussion](https://www.resetera.com/threads/hdr-games-analysed.23587/page-81#post-57151500)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

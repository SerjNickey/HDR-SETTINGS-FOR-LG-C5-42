# Cyberpunk 2077 HDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Mode: HGiG

## LG C5 Settings
- Game Optimizer: On
- Dynamic Tone Mapping: HGiG
- Peak Brightness: High
- Energy Saving: Off
- VRR: On
- ALLM: On
- Video Range / Black Level: Auto

## PS5 Pro HDR Calibration
- Screen 1: +15 clicks from minimum
- Screen 2: +15 clicks from minimum
- Screen 3: 0 clicks / minimum

Cyberpunk 2077 does not use PlayStation HDR Calibration directly. Keep PS5 calibrated correctly for the console, but set peak brightness manually in-game.

## In-Game HDR
Start with:

- HDR Mode: HDR10 PQ
- Maximum Brightness: 800
- Tone-Mapping Midpoint: 1.0
- Paper White: 200
- HDR10 PQ Saturation: 0

## If Night Scenes Are Too Dark
Try:

- Tone-Mapping Midpoint: 1.1

Use 1.0 first. 1.1 is a brighter fallback for dark scenes without pushing the image too far.

## DTM Alternative
If you prefer LG Dynamic Tone Mapping instead of HGiG:

- LG C5 Dynamic Tone Mapping: On
- Maximum Brightness: 3000
- Tone-Mapping Midpoint: 1.0
- Paper White: 200
- HDR10 PQ Saturation: 0

Use this only if you prefer a brighter, more processed image.

## Graphics Settings
For a cleaner HDR image:

- Film Grain: Off
- Chromatic Aberration: Off

## PC Note
On PC, KoKlusz reports gamma mismatch and that the game ignores peak brightness EDID / Windows color profile information. RenoDX is the preferred PC fix, but it does not apply to PS5.

If using RenoDX on PC, follow the RenoDX guide instead of copying the PS5 settings directly.

## Notes
P40L0 / TechOptimized recommends HDR10 PQ for true native HDR10 presentation. HDR10 scRGB is not the recommended console path.

For LG C5 42 with HGiG, Maximum Brightness 800 is the practical target because measured 10% HDR brightness is around 767 nits. Paper White 200 is a safe UI / average brightness value. HDR10 PQ Saturation should stay at 0 because it can alter color peak luminance.

## Sources
- [P40L0 / TechOptimized: Cyberpunk 2077 HDR Optimized Settings](https://www.patreon.com/posts/cyberpunk-2077-63872126)
- [KoKlusz HDR-Gaming-Database: Cyberpunk 2077 PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/104)
- [Creepy HDR Guide: Cyberpunk 2077 / RenoDX](https://www.hdrmods.com/Cyberpunk)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

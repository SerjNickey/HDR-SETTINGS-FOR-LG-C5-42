# Final Fantasy VII Rebirth HDR Settings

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

Final Fantasy VII Rebirth does not appear to use PS5 HDR system calibration. Keep PS5 calibrated correctly for the console, but set peak brightness with the in-game HDR Luminance slider.

## In-Game HDR
Start with:

- HDR Luminance: 7
- Brightness: 0

## Brighter Alternative
If you want a slightly brighter image:

- HDR Luminance: 8
- Brightness: 0

HDR Luminance 8 maps to about 850 nits, which is slightly above the measured peak of LG C5 42.

## If HDR Looks Gray Or Washed Out
Use:

- Brightness: 0

Do not raise Brightness first. The Brightness slider adjusts black level / overall luminance and can make HDR flatter.

## DTM Alternative
If you prefer LG Dynamic Tone Mapping instead of HGiG:

- LG C5 Dynamic Tone Mapping: On
- HDR Luminance: 10
- Brightness: 0

Use this only if you want a brighter, more processed image. HGiG with HDR Luminance 7 is the more accurate match for LG C5 42.

## PC Note
KoKlusz's PC analysis reports:

- Brightness controls overall luminance.
- HDR Brightness / HDR Luminance controls peak brightness and highlight clipping.
- Default HDR Luminance 10 is around 1000 nits.
- 0 is around 250 nits, with each tick adding roughly 75 nits.
- No gamma mismatch was detected.

RenoDX / ReShade can improve the PC presentation, but these fixes do not apply to PS5.

## Notes
HDRGamer's PS5 HDR Luminance mapping:

- 6: about 700 nits
- 7: about 770 nits
- 8: about 850 nits
- 9: about 900 nits
- 10: about 1000 nits

For LG C5 42, HDR Luminance 7 is the best match because measured 10% HDR brightness is around 767 nits.

## Sources
- [HDRGamer: Final Fantasy VII Rebirth - HDR Settings](https://www.hdrgamer.com/2024/02/final-fantasy-vii-rebirth-hdr-settings.html)
- [KoKlusz HDR-Gaming-Database: Final Fantasy VII Rebirth PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/29)
- [P40L0 / TechOptimized: Final Fantasy VII Rebirth HDR Optimized Settings](https://www.patreon.com/posts/98102266)
- [Steam Discussion: Final Fantasy VII Rebirth HDR implementation](https://steamcommunity.com/app/2909400/discussions/0/597391378287167603/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

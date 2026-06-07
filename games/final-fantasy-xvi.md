# Final Fantasy XVI HDR Settings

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

## PS5 Pro HDR Calibration For FF16
- Screen 1: +7 clicks from minimum
- Screen 2: +7 clicks from minimum
- Screen 3: 0 clicks / minimum

Final Fantasy XVI uses PS5 system HDR calibration, but the actual in-game peak brightness is much higher than the PS5 calibration pattern suggests. HDRGamer reports that +7 maps to about 750 nits in-game, which is the closest match for LG C5 42.

## In-Game HDR
Start with:

- Screen Brightness: 5
- UI Brightness: 5

## If Blacks Look Gray
Try:

- Screen Brightness: 3-4
- UI Brightness: 5

Screen Brightness mostly affects black level / gamma, so lower it carefully.

## If The Image Is Too Dark
Try:

- Screen Brightness: 6
- UI Brightness: 5

Avoid pushing Screen Brightness too high because it can flatten contrast.

## If You Do Not Want To Recalibrate PS5
Use LG Dynamic Tone Mapping instead:

- LG C5 Dynamic Tone Mapping: On
- PS5 HDR Calibration: +15 / +15 / 0
- Screen Brightness: 5
- UI Brightness: 5

This is less accurate than the +7 HGiG profile, but it avoids changing PS5 HDR calibration for one game.

## PC Note
KoKlusz's PC analysis reports:

- Brightness: gamma, default 5 is Gamma 2.2
- UI Brightness: default 5 is around 210 nits
- No apparent sRGB / Gamma 2.2 EOTF mismatch in HDR

RenoDX exists on PC to improve brightness scaling, tonemapping, and bloom, but it does not apply to PS5.

## Notes
HDRGamer's demo measurements:

- +7: about 750 nits actual game peak brightness
- +8: about 860 nits actual game peak brightness
- +15: about 2350 nits actual game peak brightness

For LG C5 42, +7 is the safest HGiG target. If you use the normal +15 PS5 calibration with HGiG, highlights can be far above the panel target.

## Sources
- [HDRGamer: Final Fantasy XVI Demo - HDR Settings](https://www.hdrgamer.com/2023/06/final-fantasy-xvi-demo-hdr-settings.html)
- [KoKlusz HDR-Gaming-Database: Final Fantasy XVI PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/30)
- [SeekingTech: How to fix Final Fantasy XVI HDR and brightness issues](https://seekingtech.com/how-to-fix-final-fantasy-xvi-hdr-and-brightness-issues/)
- [RenoDX: HDR fixes and enhancements for Final Fantasy XVI](https://www.ffxvimods.com/renodx-hdr-fixes-and-enhancements-for-final-fantasy-xvi-v1-0/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

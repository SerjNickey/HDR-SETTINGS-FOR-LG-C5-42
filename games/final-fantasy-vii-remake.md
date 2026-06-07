# Final Fantasy VII Remake Intergrade HDR Settings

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

Final Fantasy VII Remake Intergrade does not appear to use PS4 / PS5 HDR system calibration. Keep PS5 calibrated correctly for the console, but set peak brightness with the in-game HDR Luminance slider.

## In-Game HDR
Start with:

- HDR Luminance: 4
- HDR Brightness: 0
- HDR Darkness: 0
- UI Brightness: 7

## If UI Is Too Bright
Try:

- UI Brightness: 5-6

## If The Image Looks Too Dark
Check first:

- PS5 RGB Range: Automatic
- LG C5 Video Range / Black Level: Auto
- LG C5 Dynamic Tone Mapping: HGiG

Avoid raising HDR Brightness first. KoKlusz reports that HDR Brightness affects the entire range - highlights, midtones, and shadows - so it can cause clipping or a washed-out image.

## DTM Alternative
If you prefer LG Dynamic Tone Mapping instead of HGiG:

- LG C5 Dynamic Tone Mapping: On
- HDR Luminance: 10
- HDR Brightness: 0
- HDR Darkness: 0
- UI Brightness: 7

Use this only if you want a brighter, more processed image. HGiG with HDR Luminance 4 is the more accurate match for LG C5 42.

## PC Note
KoKlusz's PC analysis reports:

- HDR Luminance affects peak brightness and highlight clipping.
- HDR Brightness affects the entire range.
- HDR Darkness affects only shadows; leave it at 0.
- UI Brightness 7 is about 203 nits.
- Peak brightness is capped at 1000 nits on PC.

RenoDX can improve HDR on PC, but it does not apply to PS5.

## Notes
HDRGamer's PS5 HDR Luminance mapping:

- 2: about 600 nits
- 3: about 700 nits
- 4: about 800 nits
- 5: about 900 nits
- 6: about 1000 nits

For LG C5 42, HDR Luminance 4 is the best match because measured 10% HDR brightness is around 767 nits.

## Sources
- [HDRGamer: Final Fantasy VII Remake - PS5 HDR Settings](https://www.hdrgamer.com/2022/01/final-fantasy-vii-remake-ps5-hdr-peak.html)
- [KoKlusz HDR-Gaming-Database: Final Fantasy VII Remake Intergrade PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/28)
- [P40L0 / TechOptimized: Final Fantasy VII Remake HDR Optimized Settings](https://www.patreon.com/posts/63864974)
- [Steam Discussion: Final Fantasy VII Remake Intergrade HDR washed out](https://steamcommunity.com/app/1462040/discussions/0/3418810183130327451/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

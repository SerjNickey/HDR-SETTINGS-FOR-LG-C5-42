# The Witcher 3: Wild Hunt HDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Mode: HGiG first, DTM alternative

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

If the image looks too dim, try +18 / +18 / 0.

## In-Game HDR
Start with:

- Gamma: default / middle
- Max Monitor Brightness: 1000
- Paper White: 400

If the image is too dim:

- Paper White: 500

## DTM Alternative
If HGiG looks too dim or flat in this game:

- LG Dynamic Tone Mapping: On
- Max Monitor Brightness: 1000-1500
- Paper White: 400-500

## Notes
The Witcher 3 HDR calibration was added after patch 4.04, but the implementation has issues.

HDRGamer reports that Max Monitor Brightness adjusts peak brightness only up to a point, then stops having meaningful effect. The actual brightness is also much lower than the slider value suggests, and the test image does not match real in-game brightness.

KoKlusz reports that Max Monitor Brightness is not very useful and can be set high, while Paper White is the main practical control for scene brightness. Low Paper White values can make the game look too dim.

Do not chase the exact LG C5 42 measured peak of 750-800 nits here. The game's sliders do not map cleanly enough for that.

## Sources
- [HDRGamer: The Witcher 3 - PS4 HDR Settings](https://www.hdrgamer.com/2022/04/the-witcher-3-wild-hunt-ps4-hdr-settings.html)
- [KoKlusz HDR-Gaming-Database: The Witcher 3 PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/96)
- [RenoDX: The Witcher 3 Native HDR Fix discussion](https://github.com/clshortfuse/renodx/discussions/254)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

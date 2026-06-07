# Metal Gear Solid Delta: Snake Eater HDR / SDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Recommended mode: SDR first

## Recommendation
Metal Gear Solid Delta has a limited and problematic HDR implementation. Public analysis reports generic Unreal Engine 5 HDR behavior, gamma mismatch, hue shifts, a 1000 nit peak cap, and no proper peak brightness or paper white controls.

Use SDR first. Try HDR only if you prefer the look.

## LG C5 SDR Settings
- Picture Mode: Game Optimizer / SDR Game
- OLED Pixel Brightness: 35-50 in a dark room
- OLED Pixel Brightness: 60-80 in a bright room
- Gamma: BT.1886 or 2.2
- Black Level: Auto
- Color Gamut: Auto
- Dynamic Contrast: Off
- Peak Brightness: Off / Low

## In-Game SDR
Start with:

- HDR: Off
- Brightness: -1

If the image is too dark in jungle areas:

- Brightness: 0

If the image looks flat or gray:

- Brightness: -1 to -2

## HDR Alternative
If using HDR:

- HDR: On
- Brightness: -1

Alternative:

- Brightness: 0

Use HDR Off if the image looks washed out, color shifts are visible, or UI brightness is distracting.

## LG C5 HDR Settings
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

## Notes
KoKlusz reports that the only brightness slider is shared with SDR and appears to be a gamma adjustment from -5 to +5. Default 0 roughly corresponds to 300 nits SDR, while -1 is around 180 nits SDR and -2 is around 100 nits SDR.

For LG C5 42, -1 is the safer starting point for SDR because it avoids an overly bright, flat presentation. Use 0 only if the jungle scenes feel too dark.

## Sources
- [KoKlusz HDR-Gaming-Database: Metal Gear Solid Delta PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/45)
- [P40L0 sitemap: Metal Gear Solid Delta - HDR Optimized Settings](https://www.patreon.com/cw/techoptimized/sitemap)
- [PCGamesN: Metal Gear Solid Delta review, limited HDR controls](https://www.pcgamesn.com/metal-gear-solid-delta/review)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

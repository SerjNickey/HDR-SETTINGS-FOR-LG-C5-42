# Horizon Forbidden West HDR Settings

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

After patch 1.18, Horizon Forbidden West uses / applies PlayStation HDR Calibration settings. Use HGiG and calibrate PS5 first.

## In-Game HDR
Start with:

- Brightness: 0
- Shadows: 0
- Highlights: 0

## Punchier Highlights
If you want a little more HDR punch in sun, sparks, metal, and bright effects:

- Highlights: +5

Avoid starting with +10, because it can overblow highlights compared to reference.

## If The Image Looks Washed Out
Check first:

- LG C5 Dynamic Tone Mapping is HGiG, not On
- PS5 HDR is calibrated after enabling HGiG
- PS5 HDR is set to On When Supported / Automatic, not forced for SDR games

Then return in-game Brightness, Shadows, and Highlights to 0.

## PC / Complete Edition Note
On PC, the game exposes a different HDR setup:

- HDR Max Luminance: 800 for LG C5 42 with HGiG
- HDR Paper White: 200
- HDR Shadow Boost: 0
- HDR Highlight Boost: 0

These PC-style values should not be copied to the PS5 version if the PS5 version only shows Brightness, Shadows, and Highlights.

## Notes
P40L0 / TechOptimized reports that the PS5 version uses PlayStation HDR Calibration after patch 1.18 and has a very good but cumbersome HDR implementation.

The PS5 sliders are inter-dependent:

- Highlights controls peak HDR luminance, but not directly in nits.
- Brightness adjusts overall exposure and UI brightness, and can also affect peak luminance.
- Shadows adjusts black levels and shadow detail.

For the most accurate PS5 setup, keep all three at 0 and let PS5 HDR Calibration + HGiG handle the target luminance.

## Sources
- [P40L0 / TechOptimized: Horizon Forbidden West HDR Optimized Settings](https://www.patreon.com/posts/horizon-west-hdr-63908699)
- [KoKlusz HDR-Gaming-Database: Horizon Zero Dawn Remastered & Horizon Forbidden West PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/50)
- [ResetEra HDR games analysed: Horizon Forbidden West](https://www.resetera.com/threads/hdr-games-analysed.23587/page-92#post-82363273)
- [AVS Forum: LG 2017-2025+ OLEDs optimized settings](https://www.avsforum.com/threads/lg-2017-2025-oleds-optimized-settings-for-xbox-one-series-x-s-pc-ps4-ps5-switch-1-2-and-webos-sdr-hdr-dv.3250386/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

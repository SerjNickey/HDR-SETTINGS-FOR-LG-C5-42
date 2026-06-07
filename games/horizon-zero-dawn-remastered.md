# Horizon Zero Dawn Remastered HDR Settings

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

Horizon Zero Dawn Remastered has its own HDR sliders. Use the PS5 calibration as the console baseline, then set the in-game HDR values.

## In-Game HDR
Start with:

- HDR Max Luminance: 800
- HDR Paper White: 236
- HDR Shadow Boost: -3
- HDR Highlight Boost: -5

## Reference Alternative
If you want to keep the tone mapper closer to default:

- HDR Max Luminance: 800
- HDR Paper White: 236
- HDR Shadow Boost: 0
- HDR Highlight Boost: 0

## UI / Brightness Alternative
If the image or UI feels too bright:

- HDR Paper White: 200

Keep HDR Max Luminance at 800 for HGiG on LG C5 42.

## DTM Alternative
If you prefer LG Dynamic Tone Mapping instead of HGiG:

- LG C5 Dynamic Tone Mapping: On
- HDR Max Luminance: 4000
- HDR Paper White: 200
- HDR Shadow Boost: 0
- HDR Highlight Boost: 0

Use this only if you want a brighter, more processed image.

## Notes
KoKlusz reports that Horizon Zero Dawn Remastered uses Decima Engine HDR, defaults to peak brightness from EDID / OS calibration, and can be overridden in-game. The analysis notes no apparent sRGB/Gamma 2.2 EOTF mismatch in HDR.

HDR Paper White defaults to 236 and behaves like a screen brightness control. 200 is a safer dark-room / OLED UI alternative.

HDR Shadow Boost at -3 is close to Gamma 2.2. HDR Highlight Boost at -5 helps recover highlight detail without sacrificing too much brightness.

## Sources
- [KoKlusz HDR-Gaming-Database: Horizon Zero Dawn Remastered & Horizon Forbidden West PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/50)
- [Digital Foundry: Horizon Zero Dawn Remastered PS5 Tech Review](https://www.youtube.com/watch?v=yNkC2BOaboM)
- [P40L0 / TechOptimized: Horizon Forbidden West HDR Optimized Settings](https://www.patreon.com/posts/horizon-west-hdr-63908699)
- [AVS Forum: LG 2017-2025+ OLEDs optimized settings](https://www.avsforum.com/threads/lg-2017-2025-oleds-optimized-settings-for-xbox-one-series-x-s-pc-ps4-ps5-switch-1-2-and-webos-sdr-hdr-dv.3250386/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

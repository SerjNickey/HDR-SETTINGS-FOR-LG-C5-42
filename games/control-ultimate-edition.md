# Control Ultimate Edition HDR Settings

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

If the image looks too dim, try +18 / +18 / 0.

## In-Game HDR
Start with:

- HDR: On
- HDR Game Brightness: 200
- HDR UI Brightness: 180-200

If available:

- HDR Preset: Modern / Preset 2

If Modern / Preset 2 is not available on PS5, use the regular HDR mode and keep HDR Game Brightness around 200.

## PS5 Pro Graphics
- PSSR: On
- Unlock Frame Rate: On if VRR is enabled
- Graphics Mode: Quality for ray tracing
- Graphics Mode: Performance for smoother gameplay

## Notes
Control Ultimate Edition received HDR support on PS5 and PS5 Pro in update 1.30.

KoKlusz HDR analysis reports that Control has proper HDR modes, but on PC the better Balanced / Modern modes are exposed through the renderer.ini setting m_eHDRPreset. Modern is preset 2 and Balanced is preset 1. Console availability may differ.

HDR Game Brightness and HDR UI Brightness range from 80 to 500 nits, with default around 203 nits. Around 200 nits is a good OLED starting point.

The game can use peak brightness from system HDR calibration/profile, so there is no need to force an 800 nit value inside the game.

## Sources
- [KoKlusz HDR-Gaming-Database: Control PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/19)
- [Remedy: Control Ultimate Edition Console Update v1.30](https://remedy.helpshift.com/hc/en/4-control/faq/163-control-ultimate-edition---october-2025-console-update-v1-30/)
- [TheSixthAxis: Control HDR update for PS5 and Xbox Series X|S](https://www.thesixthaxis.com/2025/10/06/control-hdr-update-is-out-now-for-ps5-and-xbox-series-xs/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

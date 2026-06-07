# Indiana Jones and the Great Circle HDR Settings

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

Indiana Jones and the Great Circle uses / applies console HDR calibration according to P40L0, but the in-game Brightness slider strongly affects the final HDR presentation.

## In-Game HDR
Start with:

- Peak Brightness: 800
- Brightness: 12
- UI Brightness: 200-300

## If Peak Brightness Is Not Available On PS5
Use:

- PS5 HDR Calibration: +15 / +15 / 0
- Brightness: 12
- UI Brightness: 200-300

Some console builds may expose fewer HDR sliders than PC. Do not invent missing controls; use the visible sliders only.

## If HDR Looks Gray Or Washed Out
Try:

- Brightness: 10-11
- UI Brightness: 200

This lowers the scene brightness and can improve perceived contrast.

## If HDR Looks Too Dark
Try:

- Brightness: 13-15

Raise it carefully. Higher Brightness can lift the black floor and reduce contrast.

## SDR Alternative
If you dislike the HDR presentation:

- HDR: Off
- Brightness: 67-70

Several SDR guides recommend this range because the default image can be too dark.

## PC Note
KoKlusz's PC analysis lists:

- Peak Brightness: 300-10000 nits, default 1000
- Brightness: 1-100, each step is about 10 nits, default 10
- UI Brightness: 50-500 nits, default 300

KoKlusz recommends Brightness 12 because it is close to 120 nits screen brightness and matches SDR reference levels better than the default 10.

The PC version may have gamma mismatch / raised black level issues. ReShade / Lilium fixes are PC-only and do not apply to PS5.

## Notes
For LG C5 42, Peak Brightness 800 is the practical HGiG target because measured 10% HDR brightness is around 767 nits.

HDRGamer notes that the in-game Brightness slider can change peak brightness behavior and make HDR appear dim at default values. This is why Brightness 12 is a safer starting point than default 10.

## Sources
- [KoKlusz HDR-Gaming-Database: Indiana Jones and the Great Circle PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/51)
- [HDRGamer: Indiana Jones and the Great Circle - HDR Settings](https://www.hdrgamer.com/2024/12/indiana-jones-and-great-circle-hdr.html)
- [P40L0 / TechOptimized: Indiana Jones and the Great Circle HDR Optimized Settings](https://www.patreon.com/posts/indiana-jones-117451022)
- [Steam Discussion: Indiana Jones HDR impressions](https://steamcommunity.com/app/2677660/discussions/0/595135824845108441/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

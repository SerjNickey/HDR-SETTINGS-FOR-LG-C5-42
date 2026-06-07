# Star Wars Outlaws HDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Recommended mode: HGiG

## Recommendation
Use HDR with HGiG, but lower the in-game Brightness to improve contrast.

Star Wars Outlaws has usable HDR with adjustable peak brightness and UI peak brightness, but it has a raised black floor / gamma mismatch. The in-game Brightness control helps the overall exposure, but it does not fully fix gray blacks.

## LG C5 HDR Settings
- Game Optimizer: On
- Dynamic Tone Mapping: HGiG
- Peak Brightness: High
- Energy Saving: Off
- Dynamic Contrast: Off
- Color Gamut: Auto
- Video Range / Black Level: Auto
- VRR: On
- ALLM: On

## PS5 Pro HDR Calibration
Use the normal HGiG profile:

- Screen 1: +15 clicks from minimum
- Screen 2: +15 clicks from minimum
- Screen 3: 0 clicks / minimum

## In-Game HDR
Start with:

- HDR: On
- HDR Peak: 1000 nits
- HDR UI Peak: 250-400 nits
- Brightness: -5

For the LG C5 42, the real HDR peak is closer to 750-800 nits, but 1000 nits is a better practical starting point in this game. Setting peak too low can make the already lifted / mismatched presentation feel flatter.

## Fine Tuning
If the image is too dark:

- Brightness: -3 or 0
- HDR Peak: keep 1000 nits

If UI is too bright:

- HDR UI Peak: 250 nits

If UI is too dim:

- HDR UI Peak: 400 nits

If blacks still look gray, do not over-correct with TV black level. The issue is in the game's HDR/gamma behavior and cannot be fully fixed on PS5.

## DTM Alternative
Use this if you prefer a brighter image and accept less accurate highlight handling:

- LG C5 Dynamic Tone Mapping: On
- PS5 HDR Calibration: +25 / +25 / 0
- In-game HDR Peak: 4000 nits
- In-game HDR UI Peak: 250-400 nits
- In-game Brightness: -5 or -3

Dynamic Tone Mapping can make the game punchier, but it may over-brighten the image and reduce highlight detail.

## PC Note
On PC, KoKlusz reports a gamma mismatch and recommends SDR gamma emulation through ReShade with Lilium's Black Floor Fix. That is a PC-only workaround and does not apply to PS5.

KoKlusz lists the PC HDR sliders as:

- Brightness: exposure control from -10 to +10, default 0
- HDR Peak: highlight peak from 400 to 5000 nits, default 1000
- HDR UI Peak: UI brightness from 50 to 1000 nits, default 400

## Notes
The HDR implementation is solid outside the gamma / black floor problem. Lowering Brightness to around -5 improves perceived contrast, but going too low can make the image look harsh or overly processed.

The LG OLED-focused recommendations commonly favor HGiG for accuracy, with DTM only as a preference-based brighter alternative.

## Sources
- [KoKlusz / HDR-Gaming-Database: Star Wars Outlaws PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/77)
- [Best HDR Settings for Star Wars Outlaws on LG OLED](https://www.youtube.com/watch?v=7grAY5mTIUQ)
- [HDRGamer: LG TV Settings for HDR Gaming](https://www.hdrgamer.com/2022/11/lg-tv-settings-for-hdr-gaming.html)
- [HDRGamer: PS5 System HDR Settings](https://www.hdrgamer.com/2022/01/ps5-system-hdr-peak-brightness-table.html)
- [AVS Forum: LG OLED optimized settings and HDR slider guidance](https://www.avsforum.com/threads/lg-2017-2025-oleds-optimized-settings-for-xbox-one-series-x-s-pc-ps4-ps5-switch-1-2-and-webos-sdr-hdr-dv.3250386/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

# DOOM Eternal HDR Settings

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

DOOM Eternal supports HDR10 on PS5 and exposes its own HDR sliders. Use PS5 calibration as the console baseline, then tune in-game.

## In-Game HDR
Start with:

- HDR Brightness: 7.4
- HDR Saturation: 1.1
- HDR Min Stops: -8.0
- HDR Paper White / White Point: 0.20
- HDR Max Stops: 6.0

## If Blacks Look Crushed
Try:

- HDR Min Stops: -7.0

Higher values lift / clip the black point more, so use this only if shadow detail is being crushed.

## If Highlights Or Gradients Look Strange
Try:

- HDR Max Stops: 7.0-9.0

HDRGamer recommends lowering Max Stops only until there are no sharp color transition artifacts. For OLED, start at 6.0, then raise if needed.

## DTM Alternative
If HGiG looks too harsh or bright light sources feel too intense:

- LG C5 Dynamic Tone Mapping: On
- PS5 HDR Calibration: +25 / +25 / 0
- HDR Brightness: 7.4
- HDR Saturation: 1.1
- HDR Min Stops: -8.0
- HDR Paper White / White Point: 0.20
- HDR Max Stops: 6.0-9.0

Use this only if you prefer a brighter, more processed image.

## PC Note
KoKlusz's PC analysis reports:

- Peak brightness is capped around 1000 nits with no way to adjust it.
- HDR Brightness is linear gain.
- HDR Saturation is self-explanatory.
- HDR Min Stops controls black point.
- HDR White Point controls exposure.
- HDR Max Stops controls white point / clipping.
- UI is locked around 300 nits.

RenoDX exists on PC, but it does not apply to PS5.

## Notes
HDRGamer reports that the game seems to have a fixed brightness level around 1000-1200 nits and cannot be adjusted precisely. That is why the in-game sliders should be treated as visual tuning controls rather than exact nit targets.

P40L0 / ResetEra recommends HDR Brightness 7.4, Saturation 1.1, Min Stops -8.0, White Point 0.20, and Max Stops 6.0.

## Sources
- [HDRGamer: DOOM Eternal - HDR Settings](https://www.hdrgamer.com/2022/01/doom-eternal.html)
- [KoKlusz HDR-Gaming-Database: DOOM Eternal PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/24)
- [Bethesda: DOOM Eternal Next-Gen Features FAQ](https://slayersclub.bethesda.net/en-US/article/upgrading-doom-eternal-to-next-gen)
- [Digital Foundry: DOOM Eternal next-gen patch tested](https://www.digitalfoundry.net/articles/digitalfoundry-2021-doom-eternal-next-gen-patch-tested)
- [ResetEra: P40L0 recommended DOOM Eternal HDR settings](https://www.resetera.com/threads/lg-2017-2025-oleds-optimized-settings-for-xbox-one-series-x-s-ps4-ps5-switch-1-2-pc-and-webos-movies-sdr-hdr-dv.73304/page-101)

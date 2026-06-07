# Crysis Remastered HDR / SDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Recommended mode: SDR-first

## Recommendation
Use SDR first.

Crysis Remastered supports HDR on PlayStation, but the first game does not provide a proper HDR brightness / peak brightness calibration slider. HDRGamer specifically notes that HDR brightness cannot be adjusted for Crysis 1 Remastered and recommends using the TV's tone mapping.

Because of raised blacks, clipped highlights, overblown colors, and limited in-game HDR control, SDR is the cleaner main recommendation on LG C5 42.

## PS5 Settings
- HDR: On When Supported
- RGB Range: Automatic
- 4K Transfer Rate: Automatic
- Deep Color Output: Automatic

Do not use HDR Always On for SDR mode.

## LG C5 SDR Settings
- Picture Mode: Game Optimizer / SDR Game
- OLED Pixel Brightness: 35-50 in a dark room
- OLED Pixel Brightness: 60-80 in a bright room
- Gamma: BT.1886 or 2.2
- Black Level / Video Range: Auto
- Color Gamut: Auto
- Dynamic Contrast: Off
- Peak Brightness: Off / Low
- VRR: On
- ALLM: On

## In-Game SDR
Start with:

- HDR: Off
- Brightness: default / adjust to taste

If night scenes are too hard to read, raise Brightness slightly. If blacks become gray, lower it back.

## HDR Alternative
Use HDR only if you prefer the extra brightness and can accept the flawed tone mapping.

### LG C5 HDR Settings
- Game Optimizer: On
- Dynamic Tone Mapping: On
- Peak Brightness: High
- Energy Saving: Off
- Dynamic Contrast: Off
- Color Gamut: Auto
- Video Range / Black Level: Auto
- VRR: On
- ALLM: On

### PS5 Pro HDR Calibration
For DTM:

- Screen 1: +25 clicks from minimum
- Screen 2: +25 clicks from minimum
- Screen 3: 0 clicks / minimum

### In-Game HDR
- HDR: On

There is no reliable in-game HDR peak brightness target to set for Crysis 1 Remastered. Let the LG C5 handle tone mapping with DTM.

## HGiG Note
HGiG is not the main recommendation for this game. Since Crysis Remastered does not expose a usable HDR peak brightness control, HGiG can clip highlights and make the flawed HDR presentation more obvious.

## PC Note
KoKlusz reports that the PC version has possible sRGB / gamma 2.2 EOTF mismatch in HDR and that the in-game Contrast and Gamma Correction settings are broken. Do not use PC console commands or RenoDX / shader workarounds as PS5 settings.

For PC only, users discuss commands such as `r_DHDRMaxLuminance`, Black Floor Fix, Tonemapping shaders, and RenoDX. These do not apply to PS5.

## Notes
Crysis 2 Remastered and Crysis 3 Remastered are different. They use PS4 / PS5 HDR system calibration and have White Point / HDR Brightness controls. Do not copy those settings to Crysis 1 Remastered.

Backwards-Compatible lists Crysis Remastered as HDR-capable on PS5 backward compatibility, but HDR support existing does not mean the implementation is well calibrated.

## Sources
- [HDRGamer: Crysis Remastered Trilogy - PS4 HDR Settings](https://www.hdrgamer.com/2022/01/crysis-remastered-trilogy-hdr-peak.html)
- [KoKlusz / HDR-Gaming-Database: Crysis Remastered PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/103)
- [Backwards Compatible: Crysis Remastered PS4 on PS5, HDR: Yes](https://www.backwards-compatible.com/games/crysis-remastered/)
- [Digital Foundry: Crysis Remastered console tech review](https://www.digitalfoundry.net/articles/digitalfoundry-2020-crysis-remastered-console-tech-review)
- [PlayStation Universe: Crysis Remastered PS4 patch HDR fixes](https://www.psu.com/news/latest-crysis-remastered-ps4-patch-drops-ps5-frame-rate-in-performance-mode-to-30-fps/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

# Dead Space Remake HDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Recommended mode: HDR with Dynamic Tone Mapping

## Recommendation
Use HDR, but let the LG C5 handle tone mapping.

Dead Space Remake has a good HDR presentation overall, but its peak brightness is fixed and not adjustable. HDRGamer reports about 4000 nits, while the PS5 analysis tested on LG OLEDs measured the PS5 version closer to roughly 6500 nits. The game also does not appear to use PS5 / Xbox system HDR calibration.

Because the LG C5 42 cannot display 4000-6500 nits, HGiG will hard-clip more highlights. For this specific game, Dynamic Tone Mapping is the practical main recommendation.

## LG C5 HDR Settings
- Game Optimizer: On
- Dynamic Tone Mapping: On
- Peak Brightness: High
- Energy Saving: Off
- Dynamic Contrast: Off
- Color Gamut: Auto
- Video Range / Black Level: Auto
- VRR: On
- ALLM: On

## PS5 Pro HDR Calibration
The game does not meaningfully use PS5 HDR Calibration, but keep your normal system profile:

- Screen 1: +15 clicks from minimum
- Screen 2: +15 clicks from minimum
- Screen 3: 0 clicks / minimum

If you use DTM globally on the LG C5, the common LG OLED DTM profile is:

- Screen 1: +25 clicks from minimum
- Screen 2: +25 clicks from minimum
- Screen 3: 0 clicks / minimum

For Dead Space Remake specifically, changing PS5 calibration should not change the game's peak brightness behavior.

## In-Game HDR
Start with:

- HDR: Automatic / On
- Brightness: 50

If dark detail is too hidden:

- Brightness: 55

If the image looks too lifted or loses the horror mood:

- Brightness: 45

The in-game Brightness setting affects shadow visibility, not HDR peak brightness. Do not look for a Max Brightness / Paper White slider in this game.

## HGiG Alternative
Use this if you prefer a more reference-like image and accept clipped specular highlights:

- LG C5 Dynamic Tone Mapping: HGiG
- PS5 HDR Calibration: +15 / +15 / 0
- In-game HDR: Automatic / On
- In-game Brightness: 50

On HGiG, very bright lights and small highlights can clip because the game outputs far above the LG C5 42's real HDR peak.

## SDR Fallback
Use SDR only if HDR looks wrong on your setup or if you dislike the highlight clipping / DTM look:

- PS5 HDR: On When Supported
- In-game HDR: Off, if available
- Picture Mode: Game Optimizer / SDR Game
- OLED Pixel Brightness: 35-50 in a dark room
- OLED Pixel Brightness: 60-80 in a bright room
- Gamma: BT.1886 or 2.2
- Black Level / Video Range: Auto
- Color Gamut: Auto
- Dynamic Contrast: Off
- Peak Brightness: Off / Low

## PC Note
On PC, HDR can be sensitive to Windows HDR state and display mode. Some users report washed-out output after alt-tabbing or when Windows HDR and the game's HDR toggle get out of sync.

For PC, verify that HDR is actually active in the game and avoid applying PS5-specific click values. PC behavior is not the same as the PS5 Pro version.

## Notes
EA's official accessibility/settings page confirms the game has a Brightness option from 0 to 100 with default 50, calibrated by making the left image barely visible.

The PS5 HDR analysis found no elevated black floor, which is good for OLED. The main issue is not black level; it is extremely high fixed peak brightness, causing unavoidable highlight clipping unless the TV tone maps it.

## Sources
- [HDRGamer: Dead Space Remake - HDR Settings](https://www.hdrgamer.com/2023/01/dead-space-remake-hdr-settings.html)
- [Dead Space Remake HDR Analysis and Settings for PS5, tested on LG CX and LG G2](https://www.youtube.com/watch?v=07mZO9yFwic)
- [EA: Dead Space Display & Graphics Settings for PS5](https://www.ea.com/able/resources/dead-space/dead-space/ps5/display-graphics)
- [HDRGamer: PS5 System HDR Settings](https://www.hdrgamer.com/2022/01/ps5-system-hdr-peak-brightness-table.html)
- [HDRGamer: FAQ About TV Settings for HDR Gaming](https://www.hdrgamer.com/2022/11/faq-about-tv-settings-for-hdr-gaming.html)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

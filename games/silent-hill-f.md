# Silent Hill f HDR / SDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Recommended mode: SDR first

## Recommendation
Silent Hill f has a problematic native HDR implementation in the available PC analysis: generic Unreal Engine 5 HDR behavior, a 1000 nit peak cap with no manual peak control, gamma mismatch, ACES hue shifts, and skipped SDR LUT/color grading.

For PS5 Pro, I would start with SDR. Use HDR only if you prefer the look after comparing the same scene in both modes.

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
- Brightness: default / middle
- Contrast: default / middle

If the image is too dark, raise Brightness slightly. If the image looks gray or washed out, return Brightness to default and lower the TV's SDR OLED Pixel Brightness instead.

## HDR Alternative
If using HDR:

- LG C5 Dynamic Tone Mapping: HGiG
- PS5 HDR Calibration: +15 / +15 / 0
- In-game Brightness: default / middle
- In-game Contrast: default / middle

Use HDR Off if the picture looks dimmer, gray, washed out, or less color-graded than SDR.

## PC HDR Note
The strongest public analysis is for PC, not PS5. KoKlusz recommends RenoDX by Musa to fix the game's HDR issues.

Without RenoDX, native PC HDR uses two sliders shared with SDR:

- Brightness: default / middle
- Contrast: default / middle

Community workaround options include RenoDX or ReShade/Lilium HDR shaders, but these are PC-only and do not apply to PS5.

## Notes
The current reliable HDR analysis does not provide PS5-specific slider values. Do not copy PC mod settings to PS5.

The safest PS5 recommendation is SDR because the reported HDR problems affect tone curve and color grading, not just peak brightness. HGiG is still the correct TV-side starting point if you decide to test HDR.

## Sources
- [KoKlusz HDR-Gaming-Database: Silent Hill f PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/54)
- [Steam Guide: Silent Hill f HDR Brightness Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=3574080212)
- [Steam Discussion: HDR is broken - BUT I HAVE THE FIX](https://steamcommunity.com/app/2947440/discussions/0/604168007382640805/)
- [Steam Discussion: LG OLED users and Silent Hill f HDR](https://steamcommunity.com/app/2947440/discussions/0/604168222931949764/)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

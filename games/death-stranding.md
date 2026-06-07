# Death Stranding / Director's Cut HDR Settings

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

Death Stranding has its own in-game HDR calibration. Use the PS5 calibration as the console baseline, then set HDR Luminosity in-game.

## In-Game HDR
Start with:

- HDR Luminosity: 37
- Screen Brightness: 5

## If The Image Looks Washed Out
Try:

- HDR Luminosity: 37
- Screen Brightness: 4

Do not lower Screen Brightness too far, because it can crush dark detail.

## Simpler / Brighter Alternative
If you want a simpler setup and do not mind targeting closer to 1000 nits:

- HDR Luminosity: 50
- Screen Brightness: 5

This can look punchier, but on LG C5 42 it is above the panel's measured 10% HDR brightness.

## DTM Alternative
If you prefer LG Dynamic Tone Mapping instead of HGiG:

- LG C5 Dynamic Tone Mapping: On
- HDR Luminosity: 50
- Screen Brightness: 5

Avoid going far above 50 unless you specifically prefer the look. Higher luminosity values can introduce hue shift in bright colors.

## PC Note
KoKlusz's technical analysis is for Death Stranding Director's Cut on PC. It reports:

- Luminosity: peak brightness
- Luminosity 50: around 1000 nits
- Luminosity 100: around 4000 nits
- Screen Brightness: gamma
- UI brightness: hardcoded around 300 nits

KoKlusz also notes possible sRGB / Gamma 2.2 mismatch and hue shift in bright colors. RenoDX by Musa is recommended on PC, but it does not apply to PS5.

## Notes
The available mapping suggests that values from 0 to 50 scale roughly in 15 nit steps, with 50 around 1000 nits. For LG C5 42, measured 10% HDR brightness is around 767 nits, so HDR Luminosity 36-37 is the closest match.

Values above 50 use a much steeper scale in older analyses and can oversaturate or shift bright colors. For this TV, start at 37 before trying 50.

## Sources
- [HDRGamer: Death Stranding - PS4/PS5 HDR Settings](https://www.hdrgamer.com/2022/01/death-stranding-hdr-peak-brightness.html)
- [KoKlusz HDR-Gaming-Database: Death Stranding Director's Cut PC HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/21)
- [Death Stranding HDR adjustment guide](https://www.youtube.com/watch?v=Zm6NMqqndks)
- [ResetEra HDR games analysed: Death Stranding discussion](https://www.resetera.com/threads/hdr-games-analysed.23587/page-42)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

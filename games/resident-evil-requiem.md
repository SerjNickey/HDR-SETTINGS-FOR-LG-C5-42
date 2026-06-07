# Resident Evil Requiem HDR Settings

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

Resident Evil Requiem ignores peak brightness from EDID / system HDR calibration, but keep the console calibrated correctly for other HDR titles.

## In-Game HDR
Start with:

- Max Brightness (HDR): +2
- Min Brightness (HDR): -20 / minimum
- Brightness (HDR): -5

Slightly safer peak option:

- Max Brightness (HDR): +1
- Min Brightness (HDR): -20 / minimum
- Brightness (HDR): -5

If the image is too dark:

- Brightness (HDR): -4 to -3

Do not raise Min Brightness. Even small increases raise the black floor.

## Notes
KoKlusz reports that the Max Brightness (HDR) test pattern is misleading and shows different, higher values than actual gameplay. Ignore the test pattern and use measured output values.

Approximate Max Brightness (HDR) output:

- +1: 750 nits
- +2: 800 nits
- +4: 900 nits
- +6 and above: about 950 nits cap

Approximate Brightness (HDR) output:

- -5: 200 nits
- -4: 220 nits
- -3: 240 nits

Min Brightness (HDR) -20 is 0 nits and should stay at minimum for proper OLED black.

The game appears capped around 950-1000 nits regardless of higher Max Brightness settings.

## Sources
- [KoKlusz HDR-Gaming-Database: Resident Evil Requiem SDR & HDR Analysis](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/115)
- [Resident Evil Requiem HDR Review / Best HDR Settings / PS5 Pro](https://www.youtube.com/watch?v=UuQg24HOHXM)
- [Digital Foundry: Resident Evil Requiem PS5 Pro analysis](https://www.youtube.com/watch?v=I77_RuylLtk)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

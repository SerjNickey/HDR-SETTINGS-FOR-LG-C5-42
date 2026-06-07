# LG C5 42 + PlayStation 5 Pro TV Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Main use: gaming

## PS5 Video Output
Use these globally:

- Resolution: Automatic / 2160p
- VRR: Automatic
- 120 Hz Output: Automatic
- ALLM: Automatic
- 4K Transfer Rate: Automatic
- HDR: On When Supported
- Deep Color Output: Automatic
- RGB Range: Automatic

Do not use `HDR: Always On` for SDR games. It forces SDR games into an HDR container and can make contrast, gamma, and colors look wrong.

## HDR Calibration - HGiG Profile
Use this for most modern HDR games with proper calibration or in-game HDR sliders.

### LG C5
- Picture Mode: Game Optimizer
- Dynamic Tone Mapping: HGiG
- Peak Brightness: High
- OLED Pixel Brightness: 100
- Contrast: 100
- Screen Brightness / Black Level: 50 / Auto
- Color Depth: 50-55
- Color Gamut: Auto
- Dynamic Contrast: Off
- Super Resolution: Off
- Sharpness: 0-10
- Noise Reduction: Off
- MPEG Noise Reduction: Off
- Smooth Gradation: Off / Low only if banding is distracting
- TruMotion / OLED Motion: Off
- Energy Saving: Off
- Eye Comfort Mode: Off
- AI Picture / AI Brightness: Off
- Black Stabilizer: 10
- White Stabilizer: 10

### PS5 Adjust HDR
With HGiG enabled before calibration:

- Screen 1: +15 clicks from minimum
- Screen 2: +15 clicks from minimum
- Screen 3: 0 clicks / minimum

If a specific game file says otherwise, follow that game's file.

## HDR Calibration - DTM On Profile
Use this for games with fixed peak brightness, no proper peak slider, or HDR that expects TV tone mapping.

Examples from the game list:

- Dead Space Remake
- Star Wars Jedi: Fallen Order
- The Last of Us Part I
- The Last of Us Part II Remastered
- Uncharted 4
- Crysis Remastered, if using HDR

### LG C5
- Picture Mode: Game Optimizer
- Dynamic Tone Mapping: On
- Peak Brightness: High
- OLED Pixel Brightness: 100
- Contrast: 100
- Screen Brightness / Black Level: 50 / Auto
- Color Depth: 50-55
- Color Gamut: Auto
- Dynamic Contrast: Off
- Super Resolution: Off
- Sharpness: 0-10
- Noise Reduction: Off
- MPEG Noise Reduction: Off
- Smooth Gradation: Off / Low only if banding is distracting
- TruMotion / OLED Motion: Off
- Energy Saving: Off
- Eye Comfort Mode: Off
- AI Picture / AI Brightness: Off
- Black Stabilizer: 10
- White Stabilizer: 10

### PS5 Adjust HDR
With DTM On enabled before calibration:

- Screen 1: +25 clicks from minimum
- Screen 2: +25 clicks from minimum
- Screen 3: 0 clicks / minimum

Use this only for DTM profiles. Do not use +25 / +25 / 0 with HGiG games unless a specific game file says to.

## SDR Game Profile
Use this for SDR-only games and games where HDR is worse than SDR.

Examples:

- Alan Wake Remastered
- Atomic Heart
- DOOM 2016
- Dying Light 2
- Hitman World of Assassination
- Resident Evil 5 / 6 / Revelations
- The Evil Within 1 / 2
- Titanfall 2
- Wolfenstein games

### LG C5
- Picture Mode: Game Optimizer / SDR Game
- OLED Pixel Brightness: 35-50 in a dark room
- OLED Pixel Brightness: 60-80 in a bright room
- Contrast: 85-100
- Screen Brightness: 50
- Gamma: BT.1886 in a dark room
- Gamma: 2.2 in a bright room
- Black Level / Video Range: Auto
- Color Depth: 50
- Color Gamut: Auto
- Dynamic Contrast: Off
- Peak Brightness: Off / Low
- Super Resolution: Off
- Sharpness: 0-10
- Noise Reduction: Off
- MPEG Noise Reduction: Off
- Smooth Gradation: Off
- TruMotion / OLED Motion: Off
- Energy Saving: Off
- Eye Comfort Mode: Off
- AI Picture / AI Brightness: Off
- Black Stabilizer: 10
- White Stabilizer: 10

## Quick Rule
- If the game file says `HGiG`: use the HGiG profile and PS5 `+15 / +15 / 0`.
- If the game file says `DTM On`: use the DTM profile and PS5 `+25 / +25 / 0`.
- If the game file says `SDR`: use the SDR profile and keep PS5 HDR on `On When Supported`.
- If unsure: start with HGiG for modern HDR games, SDR for old PS4 games, and DTM On for games with fixed HDR brightness.

## What Not To Do
- Do not use Vivid mode.
- Do not force Color Gamut to Native/Wide.
- Do not use Dynamic Contrast for games.
- Do not use HDR Always On for SDR games.
- Do not change TV Black Level manually unless diagnosing a range mismatch.
- Do not use DTM On for every game if the game has good calibration and HGiG support.

## Notes
The LG C5 42 is commonly measured around 750-800 nits on a 10% HDR window. In game files, `800 nits` is the usual practical HGiG target unless a specific game's HDR mapping requires something else.

For games with their own HDR sliders, always follow the individual game file after setting the TV baseline.

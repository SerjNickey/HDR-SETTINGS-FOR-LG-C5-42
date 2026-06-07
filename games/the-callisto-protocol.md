# The Callisto Protocol HDR / SDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Recommended mode: HDR after black level correction

## Recommendation
Use HDR only after correcting the in-game black level.

The Callisto Protocol had a weak HDR implementation at launch, with raised blacks and a washed-out look. Later patches added separate Brightness and Black Level controls. The Black Level slider is the important one for OLED: without lowering it, dark scenes can look gray instead of black.

If you still dislike the HDR look after the black level correction, use SDR.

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

Before the later HDR patch, HDRGamer noted that the game used PS5 / Xbox system HDR calibration. After the patch, the in-game Brightness and Black Level controls became the practical adjustment points.

## In-Game HDR
Start with:

- HDR: On
- Brightness: 50
- Black Level: move left by about 50-60 clicks

Important: do not lower Brightness below the middle position. HDRGamer notes that lowering the first brightness slider below the midpoint also lowers peak brightness. If the image is too dim, raise Brightness above 50 instead.

Use Black Level, not Brightness, to fix gray blacks.

## Fine Tuning
If blacks are still gray:

- Move Black Level farther left, a few clicks at a time.

If shadow detail is crushed:

- Move Black Level slightly back to the right.

If the whole image is too dark:

- Raise Brightness above 50.

If the image looks too bright or loses the horror mood:

- Keep Brightness at 50 and adjust only Black Level.

## DTM Alternative
If HGiG looks too dim:

- LG C5 Dynamic Tone Mapping: On
- PS5 HDR Calibration: +25 / +25 / 0
- In-game Brightness: 50 or higher
- In-game Black Level: still move left by about 50-60 clicks

This gives a brighter image, but it does not solve the raised black floor by itself. You still need the in-game Black Level correction.

## SDR Fallback
Use SDR if HDR still looks dusty, gray, or low contrast:

- PS5 HDR: Off, or On When Supported with the game running in SDR if available
- In-game HDR: Off
- Gamma: Monitor sRGB, if available
- Brightness: adjust with the game's calibration pattern
- Picture Mode: Game Optimizer / SDR Game
- OLED Pixel Brightness: 35-50 in a dark room
- OLED Pixel Brightness: 60-80 in a bright room
- Gamma: BT.1886 or 2.2 on the TV
- Black Level / Video Range: Auto
- Color Gamut: Auto
- Dynamic Contrast: Off
- Peak Brightness: Off / Low

Several players report that SDR with Monitor sRGB gives deeper blacks and a cleaner horror presentation than the game's native HDR.

## PC Note
PC users have additional options that do not apply to PS5, including Engine.ini tweaks and third-party HDR workarounds. Do not copy PC-only fixes to PS5.

Some PC discussions suggest max nits around 800-1000 for LG OLEDs and sRGB gamma for better blacks, but on PS5 the safer approach is the post-patch in-game Black Level slider.

## Notes
The main issue is raised black level, not lack of HDR brightness. Lowering TV black level globally or forcing a mismatched RGB range can hide the gray look, but it may crush shadow detail and break other games. Use the game's Black Level slider first.

Keep PS5 RGB Range and LG Video Range / Black Level on Auto unless you are specifically diagnosing an HDMI range mismatch.

## Sources
- [HDRGamer: The Callisto Protocol - HDR Settings](https://www.hdrgamer.com/2022/12/the-callisto-protocol-hdr-settings.html)
- [KoKlusz / HDR-Gaming-Database: The Callisto Protocol](https://github.com/KoKlusz/HDR-Gaming-Database/discussions/18)
- [Steam: The Callisto Protocol HDR discussion, raised blacks on LG OLED](https://steamcommunity.com/app/1544020/discussions/0/3716062344553817936/)
- [Steam: The Callisto Protocol HDR looks awful discussion](https://steamcommunity.com/app/1544020/discussions/0/3770109345255100383/)
- [GameFAQs: HDR does not look good for this game](https://gamefaqs.gamespot.com/boards/308308-the-callisto-protocol/80261889)
- [HDRGamer: PS5 System HDR Settings](https://www.hdrgamer.com/2022/01/ps5-system-hdr-peak-brightness-table.html)
- [AVForums: LG 42-inch C5 review, measured 767 nits on a 10% HDR window](https://www.avforums.com/reviews/lg-42-inch-c5-oled42c5-review.22727/)

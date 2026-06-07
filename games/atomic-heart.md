# Atomic Heart SDR / HDR Settings

## Setup
- TV: LG C5 42
- Console: PlayStation 5 Pro
- Recommended mode: SDR

## Recommendation
Atomic Heart does not have native HDR support on PS5. Play it in SDR and avoid forced SDR-to-HDR conversion.

## PS5 Settings
- HDR: On When Supported

Do not use HDR Always On for this game. It will put SDR content into an HDR container and can make colors, contrast, and brightness look wrong.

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

- HDR: Off / not available
- Brightness: 1.0

If the image is too dark:

- Brightness: 1.2

If the image looks washed out:

- Brightness: 0.8

## What To Avoid
Avoid forcing HDR through PS5, TV processing, or external conversion. Atomic Heart's console version is SDR, so forced HDR is not a real HDR presentation.

## PC Note
On PC, there are experimental HDR injection methods through `Engine.ini`, Unreal Engine HDR commands, or SpecialK. These are not native HDR and can create oversaturation or loss of detail. They do not apply to PS5.

Example PC-only experimental commands often discussed online:

- `r.AllowHDR=1`
- `r.HDR.EnableHDROutput=1`
- `r.HDR.Display.OutputDevice=3` or `5`
- `r.HDR.Display.ColorGamut=2`

Use PC HDR injection only as an experiment, not as a reference setup.

## Notes
SeekingTech notes that Atomic Heart does not natively support HDR at launch and that HDR-looking issues on consoles are usually caused by the console or display converting SDR to HDR.

The in-game Brightness slider defaults to 1.0 and ranges from 0 to 2 in 0.2 steps.

## Sources
- [SeekingTech: How to fix Atomic Heart HDR issues on PS5, Xbox Series X and S](https://seekingtech.com/how-to-fix-atomic-heart-hdr-issues-on-ps5-xbox-series-x-and-s/)
- [Attack of the Fanboy: Does Atomic Heart Support HDR?](https://attackofthefanboy.com/guides/does-atomic-heart-support-hdr/)
- [Gamepur: Does Atomic Heart have HDR support?](https://www.gamepur.com/guides/does-atomic-heart-have-hdr-support)
- [Wccftech: Atomic Heart HDR injection / SpecialK notes](https://wccftech.com/atomic-heart-mods-and-tweaks-roundup-inject-hdr-force-dlaa-increase-fov-and-improve-quality-of-life/)
- [Steam Guide: Atomic Heart experimental HDR Engine.ini commands](https://steamcommunity.com/sharedfiles/filedetails/?id=2936582277)

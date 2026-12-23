# Z5 4K DX — 4K 24p with a 1.49× crop on the Nikon Z5

An experimental extension of the [WonderLantern Z5](https://github.com/WonderLantern/wonder-lantern-z5) card module that gives the Nikon Z5 a **4K UHD 24p mode with a 1.49× crop** (DX-like field of view) instead of the stock 1.7× crop, recorded in camera with no post-processing.

> **Experimental. Use at your own risk.** This runs unofficial code on your camera. It only changes memory while the camera is on (nothing is written to the camera's firmware), and in all testing the worst outcome was a frozen camera, fixed by removing the battery. Still, there is no warranty of any kind. This project is not affiliated with Nikon or with the WonderLantern authors.

> [!WARNING]
> **Only for WonderLantern C140 (firmware C125). Do not use this module with D39 (firmware D34).** The newer D39 firmware calls the card module differently, so this module does not match it and has not been tested with it. Check what is on your camera before you install: see [Requirements](#requirements).

> [!IMPORTANT]
> **Turn off the lens corrections before recording.** In the video shooting menu, set **Diffraction compensation**, **Vignette control** and **Auto distortion control** to **OFF**. Every test was done this way. With them on, the residual band gets stronger and the corrections may not line up with the wider DX crop. Details: [Recommended camera settings](#recommended-camera-settings).

## Tested on a real Nikon Z5

**Every version of this module was tested on the author's own Nikon Z5**, over dozens of test builds and recording sessions, before this release:

- many 4K 24p recordings in DX: daylight and indoor light, ISO 100 to 6400, lens-cap tests to measure the processing, several lenses including an AF Nikkor 20mm f/2.8D on the FTZ adapter;
- the field of view measured against the stock Full HD DX mode (1.49× confirmed);
- the camera's own logs checked after every test, to confirm what the module did inside the camera;
- the automatic DX switch-on tested from a 4K 24p power-on, and the manual ways in (resolution change, photo/video selector);
- returning to Full HD, 4K 30p and photo mode, which stay stock.

All this testing was done on **one camera**: the author's. It should behave the same on other Z5 bodies running the same WonderLantern firmware, but that has not been verified yet. If you try it, please open an issue with your results.

## What you get

| | Stock 4K 24p | Z5 4K DX |
|---|---|---|
| Crop factor | ~1.7× | **~1.49×** |
| Sensor area read | 3768 × 2116 | 4040 × 2272 |
| Recorded file | 3840 × 2160 | 3840 × 2160 (downscaled from 4030 × 2266) |
| Frame rate | 23.976p | 23.976p |
| Bitrate | as set by WonderLantern (~135 Mbps) | same |

- **Automatic:** power the camera on in 4K 24p and wait about 3–4 seconds. The live view blinks once and the **DX** icon appears. From then on, 4K 24p records at 1.49×.
- **Everything else stays stock:** 4K 25p, 4K 30p, Full HD and photo mode are untouched.
- **All other WonderLantern C140 features are included:** this module is the C140 card module plus the DX code. The DX code is only compiled in when the build flags below are set.

## Requirements

- A **Nikon Z5** already running the **WonderLantern C140 release**: firmware **C125** with the C140 card module. This project does not modify or distribute firmware.
  - Use the [C140 release](https://github.com/WonderLantern/wonder-lantern-z5/releases/tag/c140-20261218) and its instructions, not the newest WonderLantern release.
  - The `EG165050.BIN` that its installer generates must have this SHA-256: `a425a4f3e9ae38252a1f13819cbe982898a6b9c3e5f05572210740c18606743e`.

  | WonderLantern release | Firmware | This module (v48) |
  |---|---|---|
  | C140 (`c140-20261217`, `c140-20261218`) | C125 | Supported |
  | D39 (`d39-20261223`) | D34 | **Not supported, do not install** |
  | Any other | - | Not tested |
- A fast SD card (V30 or better) for 4K.

## Install

1. Download `Z5APP.BIN` from the [latest release](../../releases), or from `bin/` in this repository.
2. Check the file: it must be **280,972 bytes**, and its SHA-256 must match `bin/SHA256SUMS` (`e6e948ca102286beb564ddbf21855878c8480741069d09b7aceda4a1fa23aaeb`).
3. Copy it to the **root of the SD card**, replacing the existing `Z5APP.BIN` (keep a copy of the original if you want to go back).
4. Put the card in the camera and power it on.
5. **In the video shooting menu, turn OFF Diffraction compensation, Vignette control and Auto distortion control** (see [Recommended camera settings](#recommended-camera-settings)).

To uninstall, put back the original WonderLantern `Z5APP.BIN`.

## Use

1. Select **4K UHD 24p** (Frame size/frame rate) and power the camera on.
2. Wait until the live view blinks once and the **DX** icon appears (about 3–4 s after power-on).
3. Record. Lens corrections should be off: see [Recommended camera settings](#recommended-camera-settings).

Notes:
- A clip started **before** the DX icon appears is recorded at the stock 1.7× crop.
- Switching to another frame size and back to 4K 24p, or moving the photo/video selector to photo and back, also turns DX on.
- The **live view** (not the recording) may show a thin strip of random colours on the right edge before you press record. It does not appear in the recorded file.

## Recommended camera settings

**Required for the results shown here.** All testing was done with these lens corrections **turned off** in the video shooting menu. Use the same settings:

| Setting | Recommended | Why |
|---|---|---|
| **Diffraction compensation** | **Off** | Measured: it makes the residual band at the bottom of the frame about 35 % stronger. |
| **Vignette control** | **Off** | Off in all testing. Its behaviour with the DX crop has not been tested. |
| **Auto distortion control** | **Off** | Off in all testing. Its behaviour with the DX crop has not been tested. |

These corrections are tuned by Nikon for the stock 4K crop. With the wider DX crop they may not line up with the picture. If you try them on, check your footage first.

## Known limitations

- **24p only.** At 30p the larger readout does not fit in the frame time, which is also why Nikon uses a tighter crop for 4K 30p.
- **A faint residual band at the very bottom (and right edge) of the frame.** Some stage of the camera's image processing stays configured for the stock 4K crop (3744 × 2106), and the area outside it gets slightly different processing. In normal light and at low or medium ISO it is not visible (no measurable step at ISO 800 in testing). In dark scenes at high ISO a slight purple tint or faint lines can show in the bottom ~7 % of the frame. Turning off **diffraction compensation** reduces it (see [Recommended camera settings](#recommended-camera-settings)). Many attempts to find the remaining stage are documented in [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md).
- Tested on one camera only (the author's Z5); see [Tested on a real Nikon Z5](#tested-on-a-real-nikon-z5).

## How it works (short version)

The Z5 firmware contains an unused DX branch for its 4K video modes. Using the hooks the WonderLantern firmware provides, the module:
- feeds the size and crop functions a DX version of the image-area settings while the camera's real settings stay on "4K";
- extends the sensor readout to 2272 rows starting at row 768;
- crops 4030 × 2266 from a 4040-pixel line and scales it to 3840 × 2160.

When the camera powers on directly in 4K 24p, the module briefly makes the live-view manager think it is in photo mode, which makes the camera rebuild the movie pipeline. The DX settings go in while it rebuilds. Details: [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md).

## Build from source

The module is built from the WonderLantern Z5 source with [patches/wonder-lantern-z5-4k-dx.patch](patches/wonder-lantern-z5-4k-dx.patch) applied. The result is byte-identical to the release binary. See [docs/BUILD.md](docs/BUILD.md).

## Credits and license

- [WonderLantern Z5](https://github.com/WonderLantern/wonder-lantern-z5) (MIT): the firmware hooks, the card module and the build system this is based on.
- [z5mod](https://github.com/youyli03/z5mod) (MIT): the module loader and SDK.

The code in this repository is released under the MIT License (see [LICENSE](LICENSE)). It contains no Nikon firmware, keys or dumps. See [NOTICE.md](NOTICE.md).

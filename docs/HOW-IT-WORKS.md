# How Z5 4K DX works

Notes from the reverse-engineering work behind this module, for anyone who wants to continue it. Addresses are for the Z5 group-108 MAIN (base `0x10020000`) as patched by the WonderLantern firmware.

## Starting point

- Stock 4K 24p uses **image area 7**: the sensor front end reads 3768 × 2116 pixels from a 4120-pixel line (x offset 176). The scaler gets a 3744 × 2106 crop at (12, 5) and upscales it slightly to 3840 × 2160. The result is a ~1.7× crop.
- The firmware still holds a **DX branch for the movie modes** (3952 × 2250, area 5) that the stock 4K never uses. Its readout takes ~34 ms per frame: that fits 24p (41.7 ms) but not 30p (33.4 ms). This is probably why it was dropped.
- The WonderLantern firmware patches hook sites that call the card module (`vui_common(kind, regs)`). The ones used here:

| kind | site | role |
|---|---|---|
| 60 | `0x10198818` | 4K settings copy into the live-view context (`ctx + 0x4CC`: area, 0x4CD = 2 for 4K, 0x4CE = 6 for 24p). Runs every frame. |
| 61 / 62 | `0x100F9162` / `0x100F918C` | front-end record A / B lookup |
| 63 / 64 | `0x100F9810` / `0x100F947E` | front-end offset / live-view size |
| 65 | `0x101BBC06` | capture size |
| 66 | `0x1014445E` | buffer plan |
| 68 | `0x101BBCF6` | output crop for the scaler |
| 69 | `0x10145354` | live-view / recording crop table lookup (pre-hook) |
| 70 | `0x101460F2` | ELBY: sensor crop and grid (pre-hook) |

Modes: 4 = movie live view, 8 = recording, 3 = photo live view (also used while a menu or playback is open).

## What the module does

1. **The camera's real context keeps area 7.** Writing area 5 or 0 into it, at a mode change or at the start of a recording, makes the live-view manager leave the movie pipeline, or stalls the recording.
2. The crop hooks **69/70 get a copy of the context**: area 0 for the full-size (recording) group, which gives a 4030 × 2266 crop and 1.49×; area 5 for the live-view group (984 × 552).
3. **Front end, capture and buffer plan** (61–66, 68) are rewritten for a 4040-pixel line at x 40 and 2272 rows. The output crop is 4030 × 2266, and the scaler brings it down to 3840 × 2160.
4. **Sensor:** the timing-mode table in the sensor driver blob is set to 2250+ rows, and the sensor window command goes from 984 / 2116 to **768 / 2272**. Readout starts that differ from 984 by a multiple of 72 rows (912, 840, 768) give a clean picture; other values give stripes across the whole frame. Starting at 768 also pushes a sensor-side artifact (anchored near sensor row 3100) out of the frame.
5. Everything is undone when you leave 4K 24p.

## Switching on safely

- DX must be on **before** the camera builds the 4K pipeline. If it switches on part-way, the recording comes out green or the live view freezes. The module therefore only enables DX on a 4K 24p settings copy that follows a non-4K 24p one, which is a real mode change (`DX4K_ARM`).
- Powered on directly in 4K 24p, no such change ever happens, and kind 69 is not even called during boot.
- Moving the photo/video selector works: a photo-mode copy (area 0) sends the live-view manager to mode 3. The next 4K 24p copy then arrives **before** the mode-4 rebuild, and that rebuild includes kind 69.
- `DX4K_AUTOARM` reproduces this once, 1.5 s after the module starts. On each settings copy it shows area 0 until the manager reaches mode 3 (about 0.2 s), then stops. The next real copy arms DX. If mode 3 does not come within 1.5 s, it gives up and stays stock.

## The residual band (unsolved)

With the lens cap on and the contrast raised, the recording shows a sharp **processing window of about (12, 5) + 3744 × 2106 in buffer coordinates**. Those are the stock area-7 crop values. Inside the window there is a slight colour offset and fine line texture; outside there is none. In normal footage this is invisible. In dark, high-ISO scenes it can show as a faint tint or lines in the bottom ~7 % (and right edge) of the frame.

Ruled out, with a test each:
- The RAM image-size table (records 8 and 13), including writing it from the first moment after power-on. That path only serves the live view and the display.
- The column-7 crop tables and the front-end templates in the firmware image. That image is read-only even with the domain set to manager, so the pages were redirected through an L2 page table. This works, but the heap copy got reused, so it is **unsafe**.
- Image-pipeline registers at `0x2020xxxx`, `0x2038xxxx`, `0x203Cxxxx` (second instance) and `0x2006xxxx`. Register snapshots of stock and DX were compared, and the few stale values were written directly. None of them moved the window.
- The photo-aspect pre-hooks (kinds 19–28) and the photo geometry function `0x10142A7C`: not called while recording, or not area-dependent.
- Area 0 in the real context during recording: the recording stalls.

Open hypotheses: an image-processing block that has not been read, or another processor reading the ROM tables with the area 7 the main CPU still reports.

**Warning:** reading unknown register blocks while recording (`0x2014xxxx`, `0x2016xxxx`) made the camera lose the recording. Only read memory or registers you already know are safe.

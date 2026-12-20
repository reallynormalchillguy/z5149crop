# Building Z5APP.BIN

The release binary is reproducible: following these steps gives a file with SHA-256
`e6e948ca102286beb564ddbf21855878c8480741069d09b7aceda4a1fa23aaeb` (280,972 bytes).

## What you need

Everything the WonderLantern Z5 card-module build needs (see its `docs/CARD_MODULE_BUILD.md`):

- Python 3.10+ with `capstone`.
- `arm-none-eabi-gcc` **14.2.1** and its binutils on `PATH`. A different compiler version builds a working module, but not a byte-identical one.
- The two read-only firmware inputs used by `build.py`: the group-108 MAIN (`--firmware`) and the legacy MAIN (`--legacy-firmware`). You generate them yourself from Nikon's `Z_5_0150.bin` as described by WonderLantern. They are not part of this repository.

## Steps

```sh
git clone https://github.com/WonderLantern/wonder-lantern-z5.git
cd wonder-lantern-z5
git checkout e388339          # the C140 source this patch was made against
git apply /path/to/z5-4k-dx/patches/wonder-lantern-z5-4k-dx.patch

export Z5_EXTRA="-DB2_LVSZ -DJPEG_LOG -DBURST_EXTRA_BITS=0x60u -DJPEG_A42 -DJPEG_A43=1 -DJPEG_A44 -DJPEG_A45 -DSETUP_SAVE_REOPEN -DLIGHTROOM_GRAIN -DA48_CRD -DJPEG_A50 -DBURST_BOOT_OFF -DA51_KERNEL2 -DFONT_EXT -DASPECT43_FX -DA83_TRACE -DA84_FW -DA43_MASK_COLOR=0xB3000000u -DB1_LVWIN -DBAT_FONT2 -DLOAD_CLIP_FIX -DASYNC_CLIP_LOAD -DB50_WAKE_USER -DB50_DATE_STAMP -DB51_GROUP_MENU -DB82_HOLD -DSKIN_F1 -DSKIN_F2 -DSKIN_F5 -DSKIN_F7 -DIMAGE_FX_MENU -DLUT3D -DLUT_YIELD -DLUT_POPUP -DLUT_THUMBS -DIMENU_P2 -DIMENU_B101 -DIMENU_EXT -DLUT_LV -DSOFT_FOCUS -DIMENU_LUT2 -DLV_MIST -DLV_PCKICK -DLV_PCKICK_FAST -DB22_SYSMAP -DB23_PERIPH -DC12_CLKSCAN -DPXS_CAPTURE -DLIVE_PHOTO"

# the 4K DX release flags
export DX="-DDX_PROBE -DDX4K_EXP -DDX4K_ROWS2116 -DDX4K_TG2250 -DDX4K_SENWIN -DDX4K_CROP5 -DDX4K_ARM \
 -DDX4K_ROWS=2272u -DDX4K_W=4040u -DDX4K_X=40u -DDX4K_OUT_W=4030u -DDX4K_OUT_H=2266u -DDX4K_AREA_REC=0u \
 -DDX4K_SEN_FIRST=768u -DDX4K_RELEASE -DDX4K_AUTOARM"

Z5_EXTRA="$Z5_EXTRA $DX" python3 -B src/card_module/build.py --sdk src/z5mod-sdk \
  --firmware /path/to/group108/EG165050.BIN \
  --legacy-firmware /path/to/legacy/EG165050.BIN \
  -o build/dx/Z5APP.BIN
```

The output directory must not exist. The last line printed is the module SHA-256.

Without the `$DX` flags, the patched tree builds the stock C140 module byte for byte (`5b48b7f9…ab10`): every change is behind these flags.

## Flags

| Flag | What it does |
|---|---|
| `DX_PROBE` | Compiles the DX code (`dxprobe.inc`) into the module. |
| `DX4K_EXP` | Enables the 4K 24p DX logic in the C140 hooks (kinds 60–71). |
| `DX4K_ROWS2116`, `DX4K_CROP5`, `DX4K_AREA_REC=0u` | Crop and grid from the area-0/area-5 tables (copy of the context handed to the live-view crop hooks). |
| `DX4K_TG2250`, `DX4K_SENWIN`, `DX4K_ROWS=2272u`, `DX4K_SEN_FIRST=768u` | Sensor timing table and readout window: 2272 rows from row 768. |
| `DX4K_W=4040u`, `DX4K_X=40u`, `DX4K_OUT_W=4030u`, `DX4K_OUT_H=2266u` | Front-end width and offset, output crop for the scaler. |
| `DX4K_ARM` | DX only switches on after a real mode change (never in the middle of an already running 4K pipeline). |
| `DX4K_AUTOARM` | Makes that mode change by itself once after a 4K 24p power-on. |
| `DX4K_RELEASE` | No research logging and no automatic log files. |

The other `DX4K_*` and `RWS*` flags in the source are research probes from development. Most of them are read-only, a few write experimental values. They are not needed and not recommended.

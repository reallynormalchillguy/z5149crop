# NOTICE

## No affiliation

This is an independent, experimental project. It is not affiliated with, authorised by, endorsed by, or supported by Nikon Corporation, nor by the WonderLantern or z5mod authors. "Nikon" and "Z 5" are trademarks of their owners and are used only to describe compatibility.

## No firmware

This repository does not contain Nikon firmware, in original or modified form, decryption keys, extracted modules, or memory dumps. The patch holds this project's own code and firmware addresses. You must obtain the stock firmware from Nikon yourself and comply with Nikon's terms.

## Based on

- **WonderLantern Z5** (https://github.com/WonderLantern/wonder-lantern-z5, MIT, Z5 Extensions contributors): firmware hooks, card module source and build system. `bin/Z5APP.BIN` is the C140 card module built from that source with `patches/wonder-lantern-z5-4k-dx.patch`. See its NOTICE.md for the third-party material it includes (z5mod SDK, Noto fonts).
- **z5mod** (https://github.com/youyli03/z5mod, MIT, z5mod contributors): the module loader and SDK linked into `Z5APP.BIN`.

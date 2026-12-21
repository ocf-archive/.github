# Open Camera Firmware Archive

Companion reverse-engineering repositories for **[Open Camera Firmware](https://github.com/iampaulc/open-camera-firmware)** — the multi-brand camera firmware toolkit maintained by [@iampaulc](https://github.com/iampaulc).

## Main Toolkit

All unpacking, decryption, patching, repacking, re-signing, and flashing tools live in the main repository:

- **Repository:** [iampaulc/open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)
- **Full Compatibility Matrix:** [SUPPORTED_CAMERAS.md](https://github.com/iampaulc/open-camera-firmware/blob/main/SUPPORTED_CAMERAS.md)

## What Lives Here

This organization archives per-model companion repositories (**213 models**) containing firmware analysis artifacts, memory maps, and model-specific tooling across:

- **Panasonic Lumix** (M4/3, L-Mount S-Series, Compact TZ/FZ/LX)
- **Leica** (Panasonic-OEM UPD platforms)
- **Fujifilm** (`.DAT` Type 4/5/6/8 & FinePix)
- **Nikon** (Z-Series, DSLR, Nikon 1)

## Safety Note

Never modify bootloader partitions (`00_boot.bin`) and always verify decrypted MD5/checksum integrity before flashing any custom firmware image to hardware.

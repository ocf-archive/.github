# Open Camera Firmware Archive

Companion reverse-engineering repositories for **[Open Camera Firmware](https://github.com/iampaulc/open-camera-firmware)** — the multi-brand camera firmware toolkit maintained by [@iampaulc](https://github.com/iampaulc).

## Main Toolkit

All unpacking, decryption, patching, repacking, re-signing, and flashing tools live in the main repository:

- **Toolkit:** [iampaulc/open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)
- **Live Compatibility Matrix & Stats:** [SUPPORTED_CAMERAS.md](https://github.com/iampaulc/open-camera-firmware/blob/main/SUPPORTED_CAMERAS.md) (auto-generated from `models.json`)
- **All Companion Repos:** [github.com/orgs/ocf-archive/repositories](https://github.com/orgs/ocf-archive/repositories)

## Safety Note

Never modify bootloader partitions (`00_boot.bin`) and always verify decrypted MD5/checksum integrity before flashing any custom firmware image to hardware.

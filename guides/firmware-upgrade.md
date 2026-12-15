# Firmware upgrade

Notes on the official upgrade routes. The step-by-step instructions and diagrams are in the official PDFs — this page only tells you which route applies to which radio and what each route needs. Follow the PDF for the actual procedure.

## Which route

| Radio | Route | Official file |
|---|---|---|
| V12 / V12 CNC MAX | UF2 drag-and-drop into the `UF2` drive | [V12 Update Firmware Guide.pdf](V12%20Update%20Firmware%20Guide.pdf) |
| V15 / V15 Ultra / V15 RDC | UF2 drag-and-drop into the `UF2` drive | [V15 Update Firmware Guide.pdf](V15%20Update%20Firmware%20Guide.pdf) |
| V16 | Copy `.bin` to the SD card, then flash from the radio bootloader | [Guide of V16 Firmware Upgrade.pdf](Guide%20of%20V16%20Firmware%20Upgrade.pdf) |
| V16 (recovery) | Reflash over USB with EdgeTX Companion and the Zadig STM32 driver | [Guide of V16 Reflash Firmware by EdgeTX Companion.pdf](Guide%20of%20V16%20Reflash%20%26nbsp%3BFirmware%20by%20EdgeTX%20Companion.pdf) |

## Radios and upgrade posts

The radios on this page are sold by radioskyrc.com. Only V16 has a dedicated firmware-upgrade walkthrough on the blog so far; the V12, V14 and V15 routes are covered by the official PDFs above.

| Radio | Product page | Blog post |
|---|---|---|
| V12 CNC MAX | [radioskyrc.com](https://radioskyrc.com/products/helloradiosky-v12-cnc-max?utm_source=github&utm_medium=referral&utm_campaign=firmware-upgrade&utm_content=firmware-upgrade-v12) | — |
| V14 MAX R9 | [radioskyrc.com](https://radioskyrc.com/products/helloradiosky-v14-max-r9?utm_source=github&utm_medium=referral&utm_campaign=firmware-upgrade&utm_content=firmware-upgrade-v14) | — |
| V15 Ultra | [radioskyrc.com](https://radioskyrc.com/products/helloradiosky-v15-ultra?utm_source=github&utm_medium=referral&utm_campaign=firmware-upgrade&utm_content=firmware-upgrade-v15-ultra) | — |
| V15 RDC | [radioskyrc.com](https://radioskyrc.com/products/helloradiosky-v15-rdc?utm_source=github&utm_medium=referral&utm_campaign=firmware-upgrade&utm_content=firmware-upgrade-v15-rdc) | — |
| V16 MAX | [radioskyrc.com](https://radioskyrc.com/products/helloradiosky-v16-max?utm_source=github&utm_medium=referral&utm_campaign=firmware-upgrade&utm_content=firmware-upgrade-v16) | [V16 firmware upgrade guide](https://radioskyrc.com/blogs/news/v16-firmware-upgrade-guide?utm_source=github&utm_medium=referral&utm_campaign=firmware-upgrade&utm_content=firmware-upgrade-v16-post) |

## Points that trip people up

- **Install batteries first.** USB power alone is not enough for flashing on V12 / V15.
- **Bootloader entry on V12 / V15:** hold the T1 and T4 trims inward, then press SYS and MDL. Two drives appear; the one named `UF2` is the target.
- **Copy, do not extract.** Put the `.uf2` file itself on the `UF2` drive, wait for the progress indicator, then eject, unplug and reboot.
- **V16 keeps the firmware on SD.** Copy the file into the `FIRMWARE` folder, exit USB memory mode, power off, then hold T1 + T4 toward the centre while powering on for about 3 seconds and pick the file in the bootloader.
- **Same major version on both ends.** A radio and receiver on different ELRS major versions will not bind, whatever the firmware file says.
- If the upgrade fails, repeat the whole procedure before trying another file.

## Firmware files

Firmware is in [`firmware/`](../firmware/), with the official filenames unchanged. Sizes and SHA-256 hashes are in [`NOTICE.md`](../NOTICE.md).

## Official sources

- https://helloradiosky.com/download/ — official download page (Firmware tab)
- https://docs.helloradiosky.com/ — official docs hub, V15 flash section
- https://buddy.edgetx.org/#/flash — EdgeTX Buddy, for flashing EdgeTX builds directly

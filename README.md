# EdgeTX + ExpressLRS Setup Notes & Official File Mirror

Practical checklists and snippets for setting up EdgeTX radios with ExpressLRS receivers, plus a mirror of the official HelloRadioSky firmware and documents. Maintained by [HelloRadioSky](https://radioskyrc.com), an authorized reseller of HelloRadioSky radios.

This repository holds two different kinds of material:

- **Original notes** written by us: binding, first-run settings, link-quality alarms, range checks and the Betaflight side of a CRSF link. These are covered by the MIT license in `LICENSE`.
- **Official files** published by the brand: radio firmware (`firmware/`), manuals and declarations (`manuals/`), official setup guides (`guides/`), SD card content (`sd-card/`) and drawings (`drawings/`). These are mirrored for convenience only. Copyright stays with 深圳市聚创芯科技有限公司 (Shenzhen Juchuangxin Technology Co., Ltd.); they are **not** covered by the MIT license. See `NOTICE.md`.

This is an **unofficial mirror**, not the brand's primary download channel. Every file below is a byte-for-byte copy of a file that is directly downloadable from the official download page. The official page is always the source of truth:

- Official downloads: https://helloradiosky.com/download/
- Official docs hub: https://docs.helloradiosky.com/
- Official ExpressLRS flasher mirror: https://elrs.helloradiosky.com/

**Web version of the notes:** [plsboy-cell.github.io/edgetx-elrs-configs](https://plsboy-cell.github.io/edgetx-elrs-configs/)

## What is inside

| Path | Purpose |
|---|---|
| `firmware/<model>/` | Official radio and receiver firmware, original filenames unchanged |
| `manuals/` | Official manuals, quick start guides and declarations of conformity (PDF) |
| `guides/` | Official setup guides (PDF) plus our short notes on each: [firmware upgrade](guides/firmware-upgrade.md), [gimbal mode change](guides/gimbal-mode-change.md), [ELRS binding](guides/elrs-binding.md) |
| `sd-card/` | Official SD card content archives |
| `drawings/` | Official mechanical drawings (V15 SE / SF flip switch) |
| `docs/binding-checklist.md` | Bind a receiver with a binding phrase or the Bind command |
| `edgetx/model-setup-checklist.md` | 12 settings to change before the first flight |
| `edgetx/lq-telemetry-checklist.md` | Add LQ / RSSI telemetry and set useful alarms |
| `docs/range-check.md` | Bench and field range checks, antenna placement |
| `betaflight/elrs-crsf-cli.txt` | Betaflight CLI snippet for a CRSF receiver |

## Firmware

Filenames are exactly as published upstream, so they can be matched against the official page. Do not rename them: the version and language are encoded in the name.

| Radio | File in this repo | Size |
|---|---|---|
| V15 | [`V15-2.12-20260929EN-Ai-firmware.uf2`](firmware/V15/) | 2.96 MB |
| V15 | [`V15-2.12-20260929EN-NoAi-firmware.uf2`](firmware/V15/) | 2.95 MB |
| V12 MAX | [`V12-MAX-202603020-3.12ENSW2-firmware.uf2`](firmware/V12/) | 2.65 MB |
| V14 LCD | [`V14LCD-2.12-firmware.bin`](firmware/V14-LCD/), [`V14-LCD-V2.10-2025032501-firmware.bin`](firmware/V14-LCD/) | 537 KB / 519 KB |
| V14 OLED | [`V14-OLED-V2.10-20250415-firmware.bin`](firmware/V14-OLED/) | 521 KB |
| V16 | [`V16-firmware-V2.10.1-092601-EN.bin`](firmware/V16/) | 1.49 MB |
| HR7E | [`HR7E-3.5.3-FCC-firmware.bin`](firmware/HR7E/), [`HR7E-8CH-firmware.bin`](firmware/HR7E/) | 1.08 MB / 1.09 MB |
| HR8E | [`HR8E-3.5.3-FCC-firmware.bin`](firmware/HR8E/), [`HR8E-9CH-firmware.bin`](firmware/HR8E/) | 1.08 MB / 1.05 MB |

For V15 the firmware here is the build from the official download page (EN NoAi, 3,096,576 bytes). The docs hub also hosts a `HelloRadioSky-V15-2.12EN-firmware.uf2` that is not byte-identical to it; we mirror only the download-page build so there are not two different files called "2.12".

Related product pages: [V12 CNC MAX](https://radioskyrc.com/products/helloradiosky-v12-cnc-max?utm_source=github&utm_medium=referral&utm_campaign=firmware-mirror&utm_content=readme-v12-cnc-max) · [V14 MAX R9](https://radioskyrc.com/products/helloradiosky-v14-max-r9?utm_source=github&utm_medium=referral&utm_campaign=firmware-mirror&utm_content=readme-v14-max-r9) · [V15 Ultra](https://radioskyrc.com/products/helloradiosky-v15-ultra?utm_source=github&utm_medium=referral&utm_campaign=firmware-mirror&utm_content=readme-v15-ultra) · [V15 RDC](https://radioskyrc.com/products/helloradiosky-v15-rdc?utm_source=github&utm_medium=referral&utm_campaign=firmware-mirror&utm_content=readme-v15-rdc) · [V16 MAX](https://radioskyrc.com/products/helloradiosky-v16-max?utm_source=github&utm_medium=referral&utm_campaign=firmware-mirror&utm_content=readme-v16-max)

Receivers: [HR7E](https://radioskyrc.com/products/helloradiosky-hr7e?utm_source=github&utm_medium=referral&utm_campaign=firmware-mirror&utm_content=readme-hr7e) · [HR8E](https://radioskyrc.com/products/helloradiosky-hr8e?utm_source=github&utm_medium=referral&utm_campaign=firmware-mirror&utm_content=readme-hr8e)

### Not mirrored here

`V16 SD Card File.zip` is 104,951,259 bytes, above GitHub's 100 MB per-file limit for regular git (this repository does not use Git LFS). Download it from the official page instead:

- https://helloradiosky.com/download/ (tab **SD Card File** → V16)

## Quick start

1. Put the transmitter and receiver on the **same ELRS major version** (for example, both 3.x).
2. Set the **same binding phrase** on both sides. This is more repeatable than pressing Bind every time.
3. In Betaflight, enable **Serial RX** on the UART the receiver is wired to, then set the receiver protocol to **CRSF**.
4. Check the channel map (**AETR** by default), configure failsafe, and test with the props off.
5. Add LQ and RSSI to a telemetry screen before the first flight.

## Guides

Short notes on the official procedures, with the official PDF for each:

- [Firmware upgrade](guides/firmware-upgrade.md) — V12 / V15 UF2 flashing, V16 SD-card and EdgeTX Companion routes
- [Gimbal mode change](guides/gimbal-mode-change.md) — converting a gimbal between self-centering and throttle mode
- [ELRS binding](guides/elrs-binding.md) — bind button, binding phrase, and the HR8E 9-channel WebUI setup

Notes we publish on radioskyrc.com:

- [How to bind an ELRS receiver to an EdgeTX radio](https://radioskyrc.com/blogs/news/how-to-bind-elrs-receiver-edgetx?utm_source=github&utm_medium=referral&utm_campaign=repo-readme&utm_content=readme-binding-guide)
- [EdgeTX first setup: 12 settings to change](https://radioskyrc.com/blogs/news/edgetx-first-setup-12-settings?utm_source=github&utm_medium=referral&utm_campaign=repo-readme&utm_content=readme-first-setup)
- [ELRS 2.4GHz vs 900MHz: what dual-band really means](https://radioskyrc.com/blogs/news/elrs-2-4ghz-vs-900mhz-dual-band?utm_source=github&utm_medium=referral&utm_campaign=repo-readme&utm_content=readme-elrs-band)
- [HelloRadioSky V16 firmware upgrade guide: SD card steps](https://radioskyrc.com/blogs/news/v16-firmware-upgrade-guide?utm_source=github&utm_medium=referral&utm_campaign=repo-readme&utm_content=readme-v16-firmware-upgrade)
- [Gimbal mode change: Mode 1 vs Mode 2](https://radioskyrc.com/blogs/news/gimbal-mode-change-guide?utm_source=github&utm_medium=referral&utm_campaign=repo-readme&utm_content=readme-gimbal-mode-change)

## Compatibility

Written around the HelloRadioSky V12 / V14 / V15 / V16 radios and HR7 / HR8E receivers. The same steps apply to other EdgeTX radios and ELRS receivers; menu names and UART numbers differ by hardware. Always check your own manual and local RF regulations.

## Contributing

If you find a step that differs on your hardware, open an issue with the radio model, EdgeTX version and ELRS version. Please do not paste full model files with personal data.

If an official file is out of date, open an issue with the official URL and the date you checked it — we re-pull from the official page rather than editing files by hand.

## License

MIT for our own notes. See `LICENSE`. Official firmware and documents are excluded from that license and remain © 深圳市聚创芯科技有限公司; see `NOTICE.md` for the per-file source list.

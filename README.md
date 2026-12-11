# EdgeTX + ExpressLRS Setup Notes

Practical checklists and snippets for setting up EdgeTX radios with ExpressLRS receivers. Maintained by [HelloRadioSky](https://radioskyrc.com).

This is not a firmware repository. It is a set of field notes we use when preparing a radio: binding, first-run settings, link-quality alarms, range checks and the Betaflight side of a CRSF link.

**Web version:** [plsboy-cell.github.io/edgetx-elrs-configs](https://plsboy-cell.github.io/edgetx-elrs-configs/)

## What is inside

| Path | Purpose |
|---|---|
| `docs/binding-checklist.md` | Bind a receiver with a binding phrase or the Bind command |
| `edgetx/model-setup-checklist.md` | 12 settings to change before the first flight |
| `edgetx/lq-telemetry-checklist.md` | Add LQ / RSSI telemetry and set useful alarms |
| `docs/range-check.md` | Bench and field range checks, antenna placement |
| `betaflight/elrs-crsf-cli.txt` | Betaflight CLI snippet for a CRSF receiver |

## Quick start

1. Put the transmitter and receiver on the **same ELRS major version** (for example, both 3.x).
2. Set the **same binding phrase** on both sides. This is more repeatable than pressing Bind every time.
3. In Betaflight, enable **Serial RX** on the UART the receiver is wired to, then set the receiver protocol to **CRSF**.
4. Check the channel map (**AETR** by default), configure failsafe, and test with the props off.
5. Add LQ and RSSI to a telemetry screen before the first flight.

## Guides

- [How to bind an ELRS receiver to an EdgeTX radio](https://radioskyrc.com/blogs/news/how-to-bind-elrs-receiver-edgetx)
- [EdgeTX first setup: 12 settings to change](https://radioskyrc.com/blogs/news/edgetx-first-setup-12-settings)
- [ELRS 2.4GHz vs 900MHz: what dual-band really means](https://radioskyrc.com/blogs/news/elrs-2-4ghz-vs-900mhz-dual-band)

## Compatibility

Written around the HelloRadioSky V12 / V14 / V15 / V16 radios and HR7 / HR8E receivers. The same steps apply to other EdgeTX radios and ELRS receivers; menu names and UART numbers differ by hardware. Always check your own manual and local RF regulations.

## Contributing

If you find a step that differs on your hardware, open an issue with the radio model, EdgeTX version and ELRS version. Please do not paste full model files with personal data.

## License

MIT. See `LICENSE`.

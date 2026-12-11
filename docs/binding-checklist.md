# ELRS binding checklist

Use this when a receiver has never been bound, or after changing firmware.

## What you need

- EdgeTX radio with internal or external ExpressLRS
- ELRS receiver wired to a flight controller or test power
- Charged radio battery
- Betaflight (or another configurator) if you want to verify channels

## Method 1: binding phrase (recommended)

- [ ] Power the receiver and connect to its Wi-Fi access point (for example `ExpressLRS RX`).
- [ ] Open the web interface and enter a binding phrase.
- [ ] Save and reboot the receiver.
- [ ] On the radio: **Tools → ExpressLRS**, enter the same binding phrase, save.
- [ ] Power-cycle both. The receiver LED should go solid when the link is up.
- [ ] Check LQ / RSSI on the radio telemetry page.

Every receiver set to the same phrase will connect to the radio. Use a phrase you can remember; treat it like a password.

## Method 2: Bind command

- [ ] Put the receiver into bind mode. On most receivers, power-cycle it three times (about one second on, one second off) until it blinks rapidly.
- [ ] On the radio: **Tools → ExpressLRS**. Select the correct internal or external module.
- [ ] Choose **Bind** and confirm.
- [ ] Wait for the receiver LED to go solid.

Both sides must run the same ELRS major version. A 3.x transmitter will not bind to a 2.x receiver.

## Betaflight side

- [ ] **Ports**: enable **Serial RX** on the UART the receiver uses.
- [ ] **Configuration → Receiver**: set the receiver mode to **Serial (CRSF)**.
- [ ] Set the channel map to **AETR** unless your build expects a different order.
- [ ] Power-cycle and confirm every channel moves smoothly in the Receiver tab.
- [ ] Configure failsafe and test it with the props off.

## Troubleshooting

| Symptom | Check |
|---|---|
| LED keeps blinking after Bind | ELRS versions differ, or Bind was sent on the wrong module |
| LED solid, no stick movement | Serial RX not enabled, wrong UART, or wrong receiver protocol |
| Channels in the wrong order | Channel map mismatch |
| Works on the bench, fails at range | Antenna damage or placement, power limits, packet rate |
| Receiver will not enter bind mode | Power-cycle timing; use the binding phrase method instead |

## Related guide

[How to bind an ELRS receiver to an EdgeTX radio](https://radioskyrc.com/blogs/news/how-to-bind-elrs-receiver-edgetx)

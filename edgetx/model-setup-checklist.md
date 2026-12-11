# EdgeTX first-run checklist

Twelve settings to change before the first flight. Menu names are from EdgeTX 2.9 / 2.10; your radio may differ slightly.

- [ ] **1. Date and time** — set the clock so logs and telemetry timestamps are usable.
- [ ] **2. Stick and slider calibration** — centre the sticks, move to the corners, move sliders through their range. Check the channel monitor for smooth full travel.
- [ ] **3. Battery range** — for a 2S Li-ion pack, start with 6.0 V minimum and 8.4 V maximum, low warning around 6.8 V. Verify the reading with a multimeter.
- [ ] **4. ADC filter** — turn it off for Betaflight multirotors; let the flight controller handle filtering.
- [ ] **5. Model name** — create a new model and name it after the aircraft, not "Model 2".
- [ ] **6. Internal RF** — set CRSF/ELRS and choose a packet rate: 250 Hz default, 500/1000 Hz for racing, 50/100 Hz for long range.
- [ ] **7. Telemetry ratio and sensors** — start around 1:64, run Discover Sensors, confirm LQ / RSSI / battery voltage.
- [ ] **8. Failsafe** — set a custom failsafe with throttle low, or Hold if the flight controller handles it. Test with props off.
- [ ] **9. Switch and throttle warnings** — enable warnings for arm, flight mode and throttle.
- [ ] **10. Timer and throttle cut** — add a countdown timer and a dedicated throttle cut switch.
- [ ] **11. Backlight, haptic, inactivity alarm** — make the screen readable outdoors and stop the radio draining in a bag.
- [ ] **12. Backup** — copy the model files to the SD card and to your computer.

## Model Match

If your radio and receiver support ELRS Model Match, enable it. It ties a receiver to one model slot and prevents flying with the wrong model selected.

## Related guide

[EdgeTX first setup: 12 settings to change before you fly](https://radioskyrc.com/blogs/news/edgetx-first-setup-12-settings)

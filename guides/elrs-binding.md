# ELRS binding

Notes on the two official binding methods, plus the extra WebUI step that the HR8E needs on ELRS 4.0 and later. The full official procedures are in the PDFs linked below; the checklist in [`docs/binding-checklist.md`](../docs/binding-checklist.md) covers the same ground with a Betaflight follow-up.

Official files:

- [HR8E 9CH Setup Guide on ELRS 4.0 and later.pdf](HR8E%209CH%20Setup%20Guide%20on%20ELRS%204.0%20and%20later.pdf)
- [HR8E HR7E SBUS Setup Guide.pdf](HR8E%20HR7E%20SBUS%20Setup%20Guide.pdf)
- [HR8E Quick Start Guide.pdf](../manuals/HR8E%20Quick%20Start%20Guide.pdf)
- [HR7E Quick Start Guide.pdf](../manuals/HR7E%20Quick%20Start%20Guide.pdf)

## Method 1: Bind button

1. Power on the receiver, its LED comes on, then power it off.
2. Repeat that power cycle a second time.
3. Power on a third time: the LED double-blinks, which means the receiver is in bind mode.
4. On the radio choose **BIND** and confirm.

The HR8E / HR7E SBUS setup guide shows a second trigger: a long press on the receiver button.

## Method 2: binding phrase (recommended)

Do this on both ends and they bind automatically from then on.

1. On the radio open the **ExpressLRS** LUA, go to **WiFi Connectivity**, enable WiFi.
2. Join the radio's WiFi (`ExpressLRS TX`, default password `expresslrs`) and open `http://10.0.0.1/` in a browser.
3. Enter your binding phrase, save and reboot.
4. Power the receiver and wait about 60 seconds until the LED blinks rapidly — that is WiFi mode.
5. Join `ExpressLRS RX` (default password `expresslrs`), open `http://10.0.0.1/`, enter the same phrase, save and reboot.

A binding phrase is not a secret — it can be read out of the receiver. Treat it as an identifier, not as a password.

## HR8E 9-channel on ELRS 4.0 and later

1. Power the receiver and wait about 60 seconds for the rapid blink (WiFi mode).
2. Join its WiFi (`ExpressLRS`) and open `http://10.0.0.1/`, password `expresslrs`.
3. Configure the receiver as shown in the PDF. If CH9 has to output PWM rather than CRSF/SBUS, set it to 50 Hz at the step the guide marks as STEP 5.

## Receivers and binding post

The receivers covered here, and the long-form binding walkthrough, are on radioskyrc.com (the authorized dealer storefront for these radios):

- [HR8E ELRS receiver](https://radioskyrc.com/products/helloradiosky-hr8e?utm_source=github&utm_medium=referral&utm_campaign=elrs-binding&utm_content=elrs-binding-hr8e)
- [HR7E ELRS receiver](https://radioskyrc.com/products/helloradiosky-hr7e?utm_source=github&utm_medium=referral&utm_campaign=elrs-binding&utm_content=elrs-binding-hr7e)
- [How to bind an ELRS receiver to an EdgeTX radio](https://radioskyrc.com/blogs/news/how-to-bind-elrs-receiver-edgetx?utm_source=github&utm_medium=referral&utm_campaign=elrs-binding&utm_content=elrs-binding-post)

## SBUS output

SBUS on HR8E / HR7E needs a special firmware build, not a menu toggle: the official guide names `HR9E` for the HR8E and `HR7E-8CH` for the HR7E, which correspond to `HR8E-9CH-firmware.bin` and `HR7E-8CH-firmware.bin` in [`firmware/`](../firmware/). They are flashed over the receiver WiFi WebUI, where you select serial TX and SBUS output.

## Checks before you fly

- Radio and receiver on the same ELRS major version.
- LED solid and LQ moving on the telemetry page.
- Channel order (AETR) and failsafe verified with the props off.

## Official sources

- https://helloradiosky.com/download/ — official download page (Firmware / Manual tabs)
- https://elrs.helloradiosky.com/ — official ExpressLRS Web Flasher mirror

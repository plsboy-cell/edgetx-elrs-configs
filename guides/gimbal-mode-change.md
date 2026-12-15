# Gimbal mode change

Notes on converting a gimbal between throttle mode (no self-centering) and non-throttle mode (self-centering). The screw positions are shown in the official PDF — the text below only says which direction each adjustment goes. Open the PDF before touching a screwdriver.

Official file: [Guide on Gimbal Mode Change.pdf](Guide%20on%20Gimbal%20Mode%20Change.pdf)

## Throttle gimbal (does not self-center)

- The vertical screw goes **deep down**, which raises the lever and removes the elastic force on the gimbal.
- Spin the spring-hook screw so the hook moves to the **very top**.
- The two damping screws go **down** to press on the spring steel, which gives the stick a proper damping feel instead of springing back.

## Non-throttle gimbal (self-centers)

- The vertical screw goes **up**, which lowers the lever and applies elastic force to the gimbal.
- Spin the spring-hook screw so the hook moves **down**, giving a proper auto-center force.
- The two damping screws go **up** to release the spring steel, so there is no damping force left.

## After the mechanical change

- Change the matching setting in the operating system as well: EdgeTX keeps its own per-stick mode / gimbal type setting, and a radio that is mechanically Mode 1 but configured as Mode 2 will look fine on the bench and wrong in the air.
- Re-run stick calibration after any gimbal adjustment, then check full travel and centering in the channel monitor.

## Related post

Mode 1 vs Mode 2, and which stick feel to pick, written up on our shop blog:

- [HelloRadioSky Gimbal Mode Change: Mode 1 vs Mode 2](https://radioskyrc.com/blogs/news/gimbal-mode-change-guide?utm_source=github&utm_medium=referral&utm_campaign=gimbal-mode-change&utm_content=gimbal-mode-change-post)

## Official sources

- https://helloradiosky.com/download/ — official download page (Manual tab → gimbal mode guide)
- [EdgeTX first-run checklist](../edgetx/model-setup-checklist.md) — includes the calibration step

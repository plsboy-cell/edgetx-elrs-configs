# LQ and RSSI telemetry checklist

Link Quality (LQ) is the number to watch. RSSI alone can look healthy while the link is losing packets.

## Add the sensors

- [ ] Power the radio and receiver and confirm the link.
- [ ] Open the telemetry page and run **Discover sensors**.
- [ ] Confirm `LQ` (or `1RSS` / `2RSS` on some builds) and `RSSI` appear.
- [ ] Add the values to a telemetry screen you can reach in flight.

## Set alarms

Starting points, not universal limits:

- [ ] LQ warning around **70**.
- [ ] LQ critical around **50**.
- [ ] RSSI warning based on your own range test; do not copy a number from another aircraft.

Use voice or haptic alerts if you fly with goggles. A silent alarm on a screen you cannot see is not an alarm.

## Read the numbers

- LQ near 100 on the bench is normal.
- A fast drop within a few metres usually means an antenna problem, not a power problem.
- Check antennas before raising transmit power.

## Related guides

- [ELRS 2.4GHz vs 900MHz: what dual-band really means](https://radioskyrc.com/blogs/news/elrs-2-4ghz-vs-900mhz-dual-band)
- [How to bind an ELRS receiver to an EdgeTX radio](https://radioskyrc.com/blogs/news/how-to-bind-elrs-receiver-edgetx)

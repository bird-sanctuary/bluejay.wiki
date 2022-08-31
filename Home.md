## Welcome to the Bluejay wiki!

Bluejay runs on ESCs based on the [EFM8 Busy Bee](https://www.silabs.com/mcu/8-bit/efm8-busy-bee), most notably as an upgrade to the [BLHeli_S](https://github.com/bitdump/BLHeli) firmware.

See the [settings](Settings) page for information on how to configure Bluejay.


### Digital protocol (DShot)

Unlike BLHeli_S, Bluejay does not support any traditional analog PWM based protocols.

Currently, DShot is the only supported protocol allowing for a precise and reliable signal as well as modern features such as RPM telemetry.

The following bitrates are supported:

| Bitrate | ESC Support          |
|---------|----------------------|
| 150     | `BB1 (L)`            |
| 300     | `BB1 (L)`, `BB2 (H)` |
| 600     | `BB2 (H)`            |

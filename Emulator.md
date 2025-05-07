This mode try to mimic a normal SRI/SRT/ST25TB card, with few differences:
- Sectors `0x05` and `0x06` are not limited to decrement ;
- Sector `0xff` (system area / internal is `0x80`) is not used to lock sectors/OTP ;
- Sectors `0x81` and `0x82` can be used to read **and write** UID ;
- Any writing operation to sector `0xfe` will write current emulated card into flash memory, in the current slot.

| Leds                                   | Description                    |
|----------------------------------------|--------------------------------|
| ![](images/mode_emulator.png)          | Waiting for reader commands... |

Default is to use slot #0.

## Usage with Proxmark3
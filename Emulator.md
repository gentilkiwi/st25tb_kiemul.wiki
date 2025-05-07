This mode try to mimic a normal SRI/SRT/ST25TB card, with few differences:
- Sectors `0x05` and `0x06` are not limited to decrement ;
- Sector `0xff` (system area) is not used to lock sectors/OTP ;
- UID can be personalized ;
- Any writing operation to sector `0xfe` will write current emulated card into flash memory, in the current slot.

| Leds                                   | Description                    |
|----------------------------------------|--------------------------------|
| ![](images/mode_emulator.png)          | Waiting for reader commands... |

Note: Default is to use slot #0.

## Internal sectors

| Slots support configured   | System | UID             |
|----------------------------|--------|-----------------|
| `SLOTS_ST25TB_SUPPORT_4K`  | `0x80` | `0x81` & `0x82` |
| `SLOTS_ST25TB_SUPPORT_2K`  | `0x40` | `0x41` & `0x42` |
| `SLOTS_ST25TB_SUPPORT_512` | `0x10` | `0x11` & `0x12` |

Note: Default configuration is `SLOTS_ST25TB_SUPPORT_4K`

## Usage with Proxmark3

This mode tries to mimic a normal SRI/SRT/ST25TB card, with a few differences:
- Sectors `0x05` and `0x06` are not limited to decrement ;
- Sector `0xff` (system area) is not used to lock sectors/OTP ;
- The UID is user-programmable ;
- Any write operation to sector `0xfe` stores the currently emulated card to flash memory in the current slot.

| Leds                                   | Description                    |
|----------------------------------------|--------------------------------|
| ![](images/mode_emulator.png)          | Waiting for reader commands... |

> Default is to use data from slot #0, but modifications are not persistent until write to special sector `0xfe`

## Internal sectors

| Slots support configured   | System | UID             |
|----------------------------|--------|-----------------|
| `SLOTS_ST25TB_SUPPORT_4K`  | `0x80` | `0x81` & `0x82` |
| `SLOTS_ST25TB_SUPPORT_2K`  | `0x40` | `0x41` & `0x42` |
| `SLOTS_ST25TB_SUPPORT_512` | `0x10` | `0x11` & `0x12` |

> Default configuration is `SLOTS_ST25TB_SUPPORT_4K`

## Usage with Proxmark3

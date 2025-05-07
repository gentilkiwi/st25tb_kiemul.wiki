This mode tries to mimic a normal SRI/SRT/ST25TB card, with a few differences:
- Sectors `0x05` and `0x06` are not limited to decrement ;
- Sector `0xff` (system area) is not used to lock sectors/OTP ;
- The UID is user-programmable ;
- Any write operation to sector `0xfe` stores the currently emulated card to flash memory in the current slot.

| Leds                                   | Description                    |
|----------------------------------------|--------------------------------|
| ![](images/mode_emulator.png)          | Waiting for reader commands... |

> By default, data from slot #0 is used.
> However, changes are not persistent unless written to the special sector `0xfe`.

## Internal sectors

| Slots support configured   | System | UID             |
|----------------------------|--------|-----------------|
| `SLOTS_ST25TB_SUPPORT_4K`  | `0x80` | `0x81` & `0x82` |
| `SLOTS_ST25TB_SUPPORT_2K`  | `0x40` | `0x41` & `0x42` |
| `SLOTS_ST25TB_SUPPORT_512` | `0x10` | `0x11` & `0x12` |

> Default configuration is `SLOTS_ST25TB_SUPPORT_4K`

## Usage with Proxmark3


```
[usb] pm3 --> hf 14b reader

[+]  UID: D0 02 33 00 00 00 00 FF
[+]  MFG: 02, ST Microelectronics SA France
[+] Chip: 0C, SRT512
```

```
[usb] pm3 --> hf 14b dump --ns
[+] found a SRT512 tag
[=] reading tag memory
[=] .................

[=] -------- SRT512 tag memory ---------

[=]  block#  | data        |lck| ascii
[=] ---------+-------------+---+------
[=]   0/0x00 | 00 00 00 00 |   | ....
[=]   1/0x01 | 00 00 00 00 |   | ....
[=]   2/0x02 | 00 00 00 00 |   | ....
[=]   3/0x03 | 00 00 00 00 |   | ....
[=]   4/0x04 | 00 00 00 00 |   | ....
[=]   5/0x05 | FF FF FF FF |   | ....
[=]   6/0x06 | FF FF FF FF |   | ....
[=]   7/0x07 | 00 00 00 00 |   | ....
[=]   8/0x08 | 00 00 00 00 |   | ....
[=]   9/0x09 | 00 00 00 00 |   | ....
[=]  10/0x0A | 00 00 00 00 |   | ....
[=]  11/0x0B | 00 00 00 00 |   | ....
[=]  12/0x0C | 00 00 00 00 |   | ....
[=]  13/0x0D | 00 00 00 00 |   | ....
[=]  14/0x0E | 00 00 00 00 |   | ....
[=]  15/0x0F | 00 00 00 00 |   | ....
[=] 255/0xFF | FF FF FF FF |   | ....
[=] ---------+-------------+---+------

[=] Called with no save option
```

```
[usb] pm3 --> hf 14b wrbl --block 0x05 --data 08000000
[+] SRIX4K Write block 05 - 08 00 00 00
[+] SRx write block ( ok )
```

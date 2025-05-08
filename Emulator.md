This mode tries to mimic a normal SRI/SRT/ST25TB card, with a few differences:
- Sectors `0x05` and `0x06` are not limited to decrement ;
- Sector `0xff` (system area) is not used to lock sectors/OTP ;
- The UID is user-programmable ;
- Sector `0xfe` is used for [special commands](#special-commands) (like to save currently emulated card to flash memory in the current slot)
  - Otherwise, modifications can be lost.

| Leds                                   | Description                    |
|----------------------------------------|--------------------------------|
| ![](images/mode_emulator.png)          | Waiting for reader commands... |

ℹ️ Changes are not persistent unless:
- Using special [WRITE](#saving-modifications) command ;
- ❗Pressing SW2 (right one) to save to current slot (only if not slot #0).

## Internal sectors

| Slots support configured   | Chip support   | System | UID             |
|----------------------------|----------------|--------|-----------------|
| `SLOTS_ST25TB_SUPPORT_4K`  | 4Kb, 2Kb, 512b | `0x80` | `0x81` & `0x82` |
| `SLOTS_ST25TB_SUPPORT_2K`  | 2Kb, 512b      | `0x40` | `0x41` & `0x42` |
| `SLOTS_ST25TB_SUPPORT_512` | 512b           | `0x10` | `0x11` & `0x12` |

Default configuration is `SLOTS_ST25TB_SUPPORT_4K`

## Usage with Proxmark3

_Here on slot #0 with default data_

### Getting basic information
```
[usb] pm3 --> hf 14b reader

[+]  UID: D0 02 33 00 00 00 00 FF
[+]  MFG: 02, ST Microelectronics SA France
[+] Chip: 0C, SRT512
```

> Note: Proxmark3 does not differentiate between legacy SRx chip and the newer ST25TBx series, this UID is for a `ST25TB512-AT`.
> ```
> Target  : ISO/IEC 14443-2B ST SRx (106 kbps)
> UID     : ff 00 00 00 00 33 02 d0
> Manuf   : 0x02 - STMicroelectronics
> ChipId  : 0x33 - ST25TB512-AT
> ```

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

### Playing with values on special counter `0x05` (same for `0x06`)

#### Reading original value:
```
[usb] pm3 --> hf 14b rdbl --block 0x05
[+] block 05... FF FF FF FF  | ....
```

#### Writing new one:
> ⚠️ Do not try this on a **real card** - only on the emulator!  
> Counters in sectors `0x05` and `0x06` only accept values lower than the current one. You may be unable to write into again after.
```
[usb] pm3 --> hf 14b wrbl --block 0x05 --data 08000000
[+] SRIX4K Write block 05 - 08 00 00 00
[+] SRx write block ( ok )
[usb] pm3 --> hf 14b rdbl --block 0x05
[+] block 05... 08 00 00 00  | ....
```

#### Restoring original value:
```
[usb] pm3 --> hf 14b wrbl --block 0x05 --data ffffffff
[+] SRIX4K Write block 05 - FF FF FF FF
[+] SRx write block ( ok )
[usb] pm3 --> hf 14b rdbl --block 0x05
[+] block 05... FF FF FF FF  | ....
```

### Playing with UID
> ⚠️ Do not push incorrect values, otherwise some readers can refuse to interract with.  
> ✅ Fortunately, Proxmark3 is cool with that :)

When project is configured with `SLOTS_ST25TB_SUPPORT_4K`, UID is stored in sectors `0x81` & `0x82`. Even when using 512 or 2k flavors in 4k slots.

#### Reading original value:
```
[usb] pm3 --> hf 14b reader

[+]  UID: D0 02 33 00 00 00 00 FF
[+]  MFG: 02, ST Microelectronics SA France
[+] Chip: 0C, SRT512
[usb] pm3 --> hf 14b rdbl --block 0x81
[+] block 129... FF 00 00 00  | ....
[usb] pm3 --> hf 14b rdbl --block 0x82
[+] block 130... 00 33 02 D0  | .3..
```

#### Writing new one:

You can forge a new valid UID by following format below:

| Model          | Pref   | MFG    | Chip      | Serial               |
|----------------|--------|--------|-----------|----------------------|
| `ST25TB512-AC` | `0xd0` | `0x02` | `0x1b`    | 40-bit serial number |
| `ST25TB512-AT` | `0xd0` | `0x02` | `0x33`    | 40-bit serial number |
| `ST25TB02K`    | `0xd0` | `0x02` | `0x3f`    | 40-bit serial number |
| `ST25TB04K`    | `0xd0` | `0x02` | `0x1f`    | 40-bit serial number |
| `SRIX4K`       | `0xd0` | `0x02` | `000011b` | 42-bit serial number |
| `SRIX512`      | `0xd0` | `0x02` | `000100b` | 42-bit serial number |
| `SRI512`       | `0xd0` | `0x02` | `000110b` | 42-bit serial number |
| `SRI4K`        | `0xd0` | `0x02` | `000111b` | 42-bit serial number |
| `SRT512`       | `0xd0` | `0x02` | `001100b` | 42-bit serial number |
| `SRI2K`        | `0xd0` | `0x02` | `001111b `| 42-bit serial number |

Example: `D0021F1122334455` for a `ST25TB04K` with serial number `0x1122334455`.  
> ℹ️ Do not forgot to reverse bytes order for Proxmark3!

```
[usb] pm3 --> hf 14b wrbl --block 0x81 --data 55443322 --force
[-] ⛔ block number out of range, max 127 (0x7F), got 129
[=] overriding block check
[+] SRIX4K Write block 81 - 55 44 33 22
[+] SRx write block ( ok )
[usb] pm3 --> hf 14b wrbl --block 0x82 --data 111f02d0 --force
[-] ⛔ block number out of range, max 127 (0x7F), got 130
[=] overriding block check
[+] SRIX4K Write block 82 - 11 3F 02 D0
[+] SRx write block ( ok )
```
> ℹ️ Do not forgot to use the `--force` argument to override the theoretical maximum block number.

#### Verifying UID

```
[usb] pm3 --> hf 14b reader

[+]  UID: D0 02 1F 11 22 33 44 55
[+]  MFG: 02, ST Microelectronics SA France
[+] Chip: 07, SRI4K
```

> Note: Proxmark3 does not differentiate between legacy SRx chip and the newer ST25TBx series, this UID is for a `ST25TB04K`.
> ```
> Target  : ISO/IEC 14443-2B ST SRx (106 kbps)
> UID     : 55 44 33 22 11 1f 02 d0
> Manuf   : 0x02 - STMicroelectronics
> ChipId  : 0x1f - ST25TB04K
> Serial  : 0x1122334455
> ```

## Special commands

To be able to use commands, you must send a ST25TB write instruction (`0x09`) to the special sector `0xfe`.

Format of commands: `hf 14b raw --sr --crc --data 09fe[cmd 1B][args 3B]`  
ℹ️ You can also use `hf 14b wrbl --block 0xfe --data [cmd 1B][args 3B] --force` but you will encounter error messages, and the result will not be displayed - even though the operation does succeed.

### Saving modifications

When interacting with the emulator, all changes are stored in volatile memory.  
To make modifications persistent, you must send a special write command `0xff` to the sector `0xfe`.

| CMD    | ARGS[0]  | ARGS[1] | ARGS[2] | Description                       |
|--------|----------|---------|---------|-----------------------------------|
| `0xff` | _slot #_ | `0xff`  | `0xff`  | Save modification to slot #       |
| `0xff` | `0xff`   | `0xff`  | `0xff`  | Save modification to current slot |
| `0xff` | `0x01`   | `0xff`  | `0xff`  | Save modification to slot #1      |
| `0xff` | `0x07`   | `0xff`  | `0xff`  | Save modification to slot #7      |

- Example to save modifications to the current slot:
  ```
  [usb] pm3 --> hf 14b raw --sr --crc --data 09feffffffff
  [+] received 6 bytes
  [+] CA FE BA BE [ 6D 1C ] ( ok )
  ```
- Example to save modifications to slot #2:
  ```
  [usb] pm3 --> hf 14b raw --sr --crc --data 09feff02ffff
  [+] received 6 bytes
  [+] CA FE BA BE [ 6D 1C ] ( ok )
  ```

> Results
> - ✅ - `CAFEBABE`
> - ❌ - `DECAFBAD`

### Change slot

To change the slot by the emulator, you must send a special change command `0xfe` to the sector `0xfe`.

| CMD    | ARGS[0]  | ARGS[1] | ARGS[2] | Description           |
|--------|----------|---------|---------|-----------------------|
| `0xfe` | _slot #_ | `0xff`  | `0xff`  | Change to slot #      |
| `0xfe` | `0xff`   | `0xff`  | `0xff`  | Return current slot # |
| `0xfe` | `0x01`   | `0xff`  | `0xff`  | Change to slot #1     |
| `0xfe` | `0x07`   | `0xff`  | `0xff`  | Change to slot #7     |

- Example to get current slot # :
  ```
  [usb] pm3 --> hf 14b raw --sr --crc --data 09fefeffffff
  [+] received 3 bytes
  [+] 04 [ 5C B6 ] ( ok )
  ```
  Slot # is here `0x04`
  
- Example to change to slot #7 :
  ```
  [usb] pm3 --> hf 14b raw --sr --crc --data 09fefe07ffff
  [+] received 3 bytes
  [+] 07 [ C7 84 ] ( ok )
  ```
  
> Results
> - ✅ - _slot #_
> - ❌ - `DECAFBAD`

### Restart

To restart the device by the emulator, you must send a special restart command `0x00` to the sector `0xfe`.

| CMD    | ARGS[0] | ARGS[1] | ARGS[2] | Description        |
|--------|---------|---------|---------|--------------------|
| `0x00` | `0xff`  | `0xff`  | `0xff`  | Restart the device |

Example: `hf 14b raw --sr --crc --data 09fe00ffffff -r`
> Results: n/a (that's why there is the `-r` argument, as no return is expected)
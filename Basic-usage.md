## Usage

![](images/st25tb_kiemul_indicators.png)

### Powering the Board

- Turn on the board by setting the bottom-right switch to **ON/battery**.
- To operate in battery mode, insert a **CR2032** or **LIR2032** coin cell battery.
  - **Note:** The board does **not** include a charging circuit. Use a **CR2032** (non-rechargeable) unless you have an external charger for **LIR2032** (rechargeable) cells.
- To turn off the board, set the bottom-right switch to **OFF/prog**.
  - You can power the board externally via the `VCC_TOOL` & `GND` on the programmer connector (`+3.3V`)

### Operating Modes

- Press the **MODE** button (left button) to cycle through modes.
- To start with **Advanced** modes available:
  - Hold **MODE** and press **RESET**, or power on the board with **MODE** held.
  - Release the **MODE** button **after** the first LED animation completes.

- Turn on the board by switching to `ON/battery` (the bottom right one)
  - A `CR2032` or a `LIR2032` is required to run on battery mode - but no charging circuit is integrated on the board.
- Switch modes by pressing the `MODE` button (the left one)
- (Re)start with Advanced modes available: `MODE` + `RESET` (or power-on with `MODE` pressed)
  - Release the `MODE` button **after** the first LEDs animation.

## Modes

| Mode                 | Available in | LEDs at startup                        |
|----------------------|--------------|----------------------------------------|
| [Emulator](Emulator) | Normal       | ![](images/mode_emulator.png)          |
| [Rewrite](Rewrite)   | Normal       | ![](images/mode_rewrite_searching.png) |
| [Detect](Detect)     | Advanced     | ![](images/mode_detect_searching.png)  |
| [Select](Select)     | Advanced     | ![](images/mode_select_0.png)          |
| [Learn](Learn)       | Advanced     | ![](images/mode_learn_searching.png)   |
| [Tear](Tear)         | Advanced     | ![]()                                  |
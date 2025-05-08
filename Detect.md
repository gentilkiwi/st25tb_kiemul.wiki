This mode detects whether the scanned card is an SRx or ST25TBx.  
It begins by scanning for a card while the BLUE status LED is blinking.

| Leds                                              | Description                                                                                                                       |
|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| ![](images/mode_detect_searching.png)             | Waiting for a card to be presented, or the card is **NOT** detected as SRx / ST25TBx...                                           |
| ![](images/mode_detect_st25tb_tech.png)           | The card **is** detected as SRx / ST25TBx...                                                                                      |
| ![](images/mode_detect_st25tb_tech_slot.png)      | The card **is** detected as SRx / ST25TBx, and UID can be found in SLOTS. The corresponding SLOT is now loaded in emulator memory |
| ![](images/mode_detect_st25tb_tech_ref.png)       | The card **is** detected as SRx / ST25TBx, and UID can be found in REFERENCES                                                     |
| ![](images/mode_detect_st25tb_tech_slot_ref.png)  | The card **is** detected as SRx / ST25TBx, and UID can be found in SLOTS & REFERENCES                                             |
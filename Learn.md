This mode attempts to learn a new card, load it in the emulator's memory, and save it in the current slot (#0 by default).  
It begins by scanning for a card while the BLUE status LED is blinking.

| Leds                                 | Description                                                                        |
|--------------------------------------|------------------------------------------------------------------------------------|
| ![](images/mode_learn_searching.png) | Waiting for a card to be presented...                                              |
| ![](images/mode_learn_success.png)   | Card successfully learned and saved to the current slot.                           |
| ![](images/mode_learn_fail.png)      | Failed to learn/read/save the card. The system will keep trying until it succeeds. |

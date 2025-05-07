This mode will try to write the emulator content back to the original card.  
It starts by searching to detect a card, while the BLUE status led is blinking.

| Leds                                   | Description                                                                         |
|----------------------------------------|-------------------------------------------------------------------------------------|
| ![](images/mode_rewrite_searching.png) | Searching for card                                                                  |
| ![](images/mode_rewrite_fail.png)      | UID of the presented card is different, or failed to write (it tries until success) |
| ![](images/mode_rewrite_success.png)   | UID was the same, and write & verify is OK                                          |

This mode attempts to write the emulator's content (memory can be different thant slot), back to the original card.  
It begins by scanning for a card while the BLUE status LED is blinking.

| Leds                                   | Description                                                                                                               |
|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| ![](images/mode_rewrite_searching.png) | Waiting for a card to be presented...                                                                                     |
| ![](images/mode_rewrite_success.png)   | The UID matches, and the write and verify operations completed successfully.                                              |
| ![](images/mode_rewrite_fail.png)      | The UID of the presented card is different, or the write operation failed. The system will keep trying until it succeeds. |

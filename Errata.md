* When invokes SI4463_StartRX() without SI4463_WriteTxBuffer() when asserts CMD_ERROR with CMD_ERROR_CODE 240 (decimal). If invoke write to buffer before SI4463_StartRx problems will be dissapear.

* CTS may be low during up to 1.5 seconds (checked by oscilloscope).

* After set SHARED_FIFO all fifos (TX and RX) have to cleared to apply shared FIFO

* Proper startup sequence - [Silabs community](http://community.silabs.com/t5/Proprietary-Knowledge-Base/Si4x6x-C2A-Si4x55-C2A-startup-sequence/ta-p/194868)


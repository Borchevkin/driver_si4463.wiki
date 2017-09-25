* When invokes SI4463_StartRX() without SI4463_WriteTxBuffer() when asserts CMD_ERROR with CMD_ERROR_CODE 240 (decimal). If invoke write to buffer before SI4463_StartRx problems will be dissapear.

* CTS may be low during up to 1.5 seconds (checked by oscilloscope).


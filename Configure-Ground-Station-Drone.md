# General

DroneBridge for ESP32 expects a UART that is working with `8N1` - this cannot be changed via config:
* 8 data bits
* 1 stop bit
* Parity disabled

* Baud rate can be configured
* Flow control can be configured

## PX4/Ardupilot

Set the `TELEM` port baud rate to match the one of the ESP32.  
PX4 uses the parameter `SER_TELx_BAUD` for that (replace the x with the index you configured).
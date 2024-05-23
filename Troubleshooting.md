## I am locked out. How do I reset my ESP32 running DroneBridge
There may be cases where you locked yourself out of the system & web interface. This may be the case when you do not remember the access point password anymore, ESP32 is configured as a WiFi client and the access point it tries to connect to is not available or when you have enabled an LR mode (WiFi or ESP-NOW).  

You have the following options for resetting your ESP32:  
* In WiFi Client Mode the ESP32 will switch to a failsafe mode after ~20 seconds of failing to connect to the specified access point. The ESP32 will temporarily switch to AP-Mode with SSID "Failsafe DroneBridge ESP32" and password "dronebridge". That way you can connect and update the settings.  
You can press the EN/Reset button on your ESP32 to force a restart of the ESP32. Failsafe mode will then be disabled and ESP32 will again try to connect to the access point.
* You can short-press the boot button on your ESP32 to force the reset of the mode to WiFi access point mode with password "dronebridge"
* You can long-press the boot button on your ESP32 to force a complete reset of all settings to default settings incl. reboot.

## The web interface is not loading
* Try typing the esp32's IP (AP mode it is `http://192.168.2.1`) directly instead of `dronebridge.local`
* On some Lenovo notebooks you seem to only be able to connect to the ESP32 access points website if you deactivate bluetooth

## See no data in my ground station
1. Check `UART received bytes` indicator in the web interface. If it is not showing data, then your wiring or your UART config is wrong
2. In client mode and UDP enabled the ground station must send an UDP packet to the ESP32 to be able to receive UDP data (see configuration wiki page)
3. Make sure your baud rates are aligned
4. Try TCP connection
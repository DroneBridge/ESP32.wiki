## Webinterface
1.  Connect to the wifi `DroneBridge ESP32` with password `dronebridge`
2.  In your browser type: `dronebridge.local` (Chrome: `http://dronebridge.local`) or `192.168.2.1` into the address bar.
 **You might need to disable the cellular connection to force the browser to use the WiFi connection**
3.  Configure as you please and hit `save`

![DroneBridge for ESP32 web interface](https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/dbesp32_webinterface.png)

## Configuration Options
### ESP32 Mode

#### Access Point Mode
ESP32 will create a Wi-Fi Access Point to which other ground control stations can connect.

#### WiFi Client Mode
ESP32 will connect to the specified WiFi Access Point.   
After 25 failed connection retries (~25 seconds) the ESP32 will temporarily switch to WiFi Access Point Mode with SSID `Failsafe DroneBridge ESP32` and password `dronebridge`. This mode allows you to check and change the configuration.  
On reboot, the stored configuration will be loaded. This means if you do not save a new configuration and just press the reset button on the ESP32 or you power-cycle the board, the ESP32 will load the old config. and will try to connect the the specified access point once again.

**In case of a UDP connection**, the ground station must send at least one packet (e.g. MAVLink heartbeat etc.) to the UDP port of the ESP32 to register as an endpoint. The ESP32 will then broadcast UDP messages to that packet's origin (port&ip).
Otherwise, the ESP32 will not be aware of the potential clients. The ESP32 on its own will not simply start broadcasting UDP messages.
For QGroundControl a Server Address can be specified when setting up a UDP connection. Add the ESP32s IP and port there:

![grafik](https://github.com/DroneBridge/ESP32/assets/24637325/623bef8a-8784-407d-b087-7f13e9e510a3)


#### ESP-NOW AIR Mode (In future release)
ESP-NOW enabled. ESP-NOW Mode makes the device invisible for non-ESP-NOW-enabled devices. You will not be able to change the config! You will have to manually erase the flash memory of the ESP32 and re-flash DroneBridge for ESP32 to get back into normal Wi-Fi Mode!

#### ESP-NOW GND Mode (In future release)

### Other Parameters

-   `Wifi SSID`: Up to 31 characters long. WiFi must be at least WEP protected.
-   `Wifi password`: Min. 8 characters, max 63 characters long. WiFi must be at least WEP encrypted. No support for unencrypted networks!
-   `UART baud rate`: Same as you configured on your flight controller. Try baud rates at the lower end if you see data but your GCS is not showing any of it.
-   `UART TX Pin` & `UART RX Pin`: The pins you want to use for TX & RX (UART). Check the pin out of the manufacturer of your ESP32 device. You must enter the **GPIO number**. **Flight controller UART must be 3.3V or use an inverter.** If pins are the same for TX & RX the UART connection will not be established (UART remains closed).
-   `RTS PIN Number` & `CTS PIN Number`: Set to different pins to enable UART HW flow control. Enter the **GPIO** pin number of the connected pin on your ESP32.
-   `UART RTS Threshold`: Set any number of bytes between 0-127. It is used only when UART flow control is enabled.
-   `UART serial protocol`: MultiWii-based or MAVLink-based - configures the parser. MAVLink is transparent (no parsing - all kinds of data allowed as long as it is a continuous stream)
-   `Transparent packet size`: Only used with 'serial protocol' set to transparent/MAVLink. Length of UDP packets in transparent mode. **ESP-NOW only supports packets <250bytes**. The packet size will be capped/internally set to 250 bytes if specified higher.
-   `LTM frames per packet`: Buffer the specified number of packets and send them at once in one packet
-   `MSP & LTM to same port`: **This feature is currently not implemented! And will be removed.** Parser can detect MSP and LTM frames. While the ESP32 will receive both on the same UART, it can send the MSP and LTM stream to different destination ports via UDP.
-   `Gateway IP address`: IPv4 address you want the ESP32 access point to have

Most options require a restart/reset of the ESP32 module

# Parameters For Officialy Supported Hardware
## Official ESP32C3 board HW v1.1 (with flow control)
`UART TX Pin: 6`  
`UART RX Pin: 7`  
`UART RTS Pin: 5`  
`UART CTS Pin: 4`  

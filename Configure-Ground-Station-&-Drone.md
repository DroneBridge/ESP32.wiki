# General

DroneBridge for ESP32 expects a UART that is working with `8N1` - this cannot be changed via config:
* 8 data bits
* 1 stop bit
* Parity disabled
* Baud rate can be configured
* Flow control can be configured

## QGroundControl & PX4

Set the `TELEM` port baud rate to match the one of the ESP32.  
PX4 uses the parameter `SER_TELx_BAUD` for that (replace the x with the index you configured).

When using ESP32 in Wi-Fi client mode and you want UDP as a protocol you need to add the ESP32 as a server in your connection settings:  
![Configure UDP for DroneBridge for ESP32](https://github.com/DroneBridge/ESP32/assets/24637325/623bef8a-8784-407d-b087-7f13e9e510a3)

When MAVLink is set as the telemetry protocol, the ESP32s will inject RadioStatus messages into the data link to report RSSI and (if supported by the ESP) the noise level. Depending on how your setup is designed you will see the corresponding values in QGroundControl:    
![Telemetry link RSSI display in MAVLink moed](https://github.com/user-attachments/assets/aabcc3f4-0b8f-477e-86df-7e40dba43252)

## MissionPlanner
When the MAVLink telemetry protocol is selected, each ESP32 will register with the GCS via heartbeats. Using MissionPlanner you can select the device via the dropdown menu. Make sure to choose the drone to see its telemetry. The picture below displays a setup using ESPNOW and a ESP32 acting as GND station (255) and one as an AIR unit (1).

![DroneBridge ESP32 devices will each register with the GCS](https://github.com/user-attachments/assets/b32ff90e-9664-435a-8375-3e40a9932bf5)


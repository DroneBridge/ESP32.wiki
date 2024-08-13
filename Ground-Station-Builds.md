Different examples on how to build a DroneBridge for ESP32 ground station that uses the ESP-NOW protocol and the official hardware boards. 

<img src="https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/GNDStations.jpg" alt="Different types of groudn stations for DroneBridge for ESP32 featuring external antennas" height="500px">

# Differences
The proposed examples all have an external antenna. The designs differ on the type of external antenna (patch or RP-SMA) and the type of connection interface to the computer (FTDI vs onboard USBSerial)

# FTDI Interface - RP-SMA Antenna
This concept uses an additional UART to USB adapter (FTDI) with 3.3V signal level and a dedicated 5V power line from the USB port to power the official DroneBridge for ESP32 board. The UART to USB adapter is connected to the TELEM1 port of the official board. The default pins for TX/RX remain unchanged. This setup is the most robust one since the additional adapter removes the need to reset/reboot the ESP32 every time the GCS closes the connection.
 
The buttons for resetting the settings (S) and the reboot button (R) can be accessed on the back of the case.    
The case is optimized for M3 screws and 3D printers.

<img src="https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/Render_GND_Big.png" alt="DroneBridge for ESP32 ground unit with external RP-SMA antenna and FTDI adapter - render top view" width="600px">

<img src="https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/Render_GND_Big_Closed.png" alt="DroneBridge for ESP32 ground unit with external RP-SMA antenna and FTDI adapter - render bottom view showing settings reset button and reboot button" width="600px">

<img src="https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/Open_Big_GNDStations.jpg" alt="DroneBridge for ESP32 ground unit with external RP-SMA antenna and FTDI adapter - open 3D printed case showing the wiring connection to the official DroneBridge for ESP32 board" width="600px">

# USBSerial Interface - RP-SMA Antenna
This design is similar to the one above. The sole difference is the absence of the additional FTDI adapter. This means that the special firmware `USBSerial` needs to be flashed. This firmware flavour will use the onboard USB/JTAG interface to send and receive data. The onboard UART on the TELEM1 port is deactivated and unused.    
This makes for a more compact ground station setup. 

Note that the device must be reset (R) every time the GCS disconnects, since the diconnect will trigger the switch to "download mode" on the ESP32. In that mode the device is not operating correctly. This is not an issue of the ESP32 but of the GCS Software.

<img src="https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/Render_GND_Small_Closed.png" alt="DroneBridge for ESP32 ground unit with external RP-SMA antenna and no FTDI adapter - render top view" width="600px">

<img src="https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/Render_GND_Small_Closed2.png" alt="DroneBridge for ESP32 ground unit with external RP-SMA antenna and no FTDI adapter - render top view" width="600px">


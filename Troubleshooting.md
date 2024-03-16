# Troubleshooting

## The web interface is not loading
* Try typing the esp32's IP (AP mode it is `http://192.168.2.1`) directly instead of `dronebridge.local`
* On some Lenovo notebooks you seem to only be able to connect to the ESP32 access points website if you deactivate bluetooth

## See no data in my ground station
1. Check `UART received bytes` indicator in the web interface. If it is not showing data, then your wiring or your UART config is wrong
2. In client mode and UDP enabled the ground station must send an UDP packet to the ESP32 to be able to receive UDP data (see configuration wiki page)
3. Make sure your baud rates are aligned
4. Try TCP connection
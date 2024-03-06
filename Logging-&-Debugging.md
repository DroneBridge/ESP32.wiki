# Optain Serial Logs

DroneBridge for ESP32, like all other ESP32 projects, logs data via the serial output. In case of bugs or errors you can read those logs in real time.

For officially supported boards just connect the USB port of the board to your computer. Alternatively you can connect a serial to USB adapter to the debugging port of the board (TX & RX pins).

Any serial monitor application will work, however for ease of use I do recommend [ESPHome WebTools](https://esphome.github.io/esp-web-tools/). This will only work on Chrome based browsers (e.g. Google Chrome or Microsoft Edge).

## Steps
1. Connect the ESP32 board to your computer (USB or serial to USB adapter)
2. Go to [ESPHome WebTools](https://esphome.github.io/esp-web-tools/) using Chrome or Edge as a browser
3. Under "Try a live demo" Click connect and select the serial device that represents your ESP32 board  
_The button will be invisible if your browser is not Chrome-based_
4. Select Logs & Console
5. Click "Reset Device" on the bottom right corner to trigger a reboot an start logging

Now you can observe the startup sequence of the device and check for any errors!

## Pictures
Here are some pictures that illustrate the steps:

![Connect](https://github.com/DroneBridge/ESP32/assets/24637325/f06ef5f4-04f4-4376-824d-75cea25611bc)

![Logs & Console](https://github.com/DroneBridge/ESP32/assets/24637325/500eebcb-e9e9-4361-83b5-7a5d7299f9e4)

![Reset Device](https://github.com/DroneBridge/ESP32/assets/24637325/82df8c00-3b4e-4dc1-823b-5f933458ee99)



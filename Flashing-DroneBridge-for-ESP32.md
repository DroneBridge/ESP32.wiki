# Officially Supported Boards

1. Connect the ESP32 via USB to your computer
2. [Determine the serial port number](https://www.pololu.com/docs/0J67/4.5) e.g. via the Windows Device-Manager - in this example it will be COM4
3. [Download the latest release of DroneBridge for ESP32 from github](https://github.com/DroneBridge/ESP32/releases) and extract the `esp32c3` folder
4. Choose any of the below options in order to flash the pre-compiled firmware

## Online Serial Flasher
This options requires no download of any additional tool and works on all platforms. However, it requires you to use Microsoft Edge or Chrome.  
For detailed instructions on the web-based tool [please refer to this page](https://learn.adafruit.com/adafruit-magtag/web-serial-esptool).  

1. Navigate to: [https://adafruit.github.io/Adafruit_WebSerial_ESPTool/](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/)
2. Select 115200 as the baud rate (top right corner) and connect to the ESP32 serial device (e.g. COM4)
3. TBD

## ESP-Tool (console)

1. [Install esptool.py via pip](https://docs.espressif.com/projects/esptool/en/latest/esp32)
2. Erase the flash first with `esptool.py -p COM4 erase_flash` (may not be necessary with all releases, but prevents issues)
3. Change to the extracted esp32c3 folder (the pre-compiled release files of DroneBridge for ESP32 you downloaded from github)
4. Run the flashing command that came with the release binaries for the esp32c3. It may look something like:  
`esptool.py -p (PORT) -b 115200 --before default_reset --after hard_reset --chip esp32c3  write_flash --flash_mode dio --flash_size 2MB --flash_freq 80m 0x0 bootloader.bin 0x8000 partition-table.bin 0x10000 db_esp32.bin 0x110000 www.bin`

## ESP-Tool (GUI - Windows only)
TBD

# Unofficially Supported Boards

Run the command specified with the release binary and for your board using `esptool.py` erase the flash first running `esptool.py -p <port> erase_flash`
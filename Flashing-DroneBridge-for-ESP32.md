# General
You have three options to flash/install DroneBridge for ESP32 to your device.

1. [Use the official Online Serial Flasher for DroneBridge](#Official-Online-Serial-Flasher) (recommended)
2. [Use the General Purpose Online Serial Flasher](#Online-Serial-Flasher)
3. [Use the official espressif python-based tool esptool.py](#esp-tool-console) 

In any case, go and conduct the following steps first:

1. Connect the ESP32 via USB to your computer
2. [Determine the serial port number](https://www.pololu.com/docs/0J67/4.5) e.g. via the Windows Device-Manager - in this example it will be COM4
3. Choose any of the below options to flash the pre-compiled firmware

## Official Online Serial Flasher

This is the most convenient and fool-proof way to install DroneBridge for ESP32.

<img width="350px" src="https://github.com/user-attachments/assets/e7d2dfdc-be1c-4d92-9f09-b415e879a3d7" alt="DroneBridge for ESP32 official flashing tool"/>

1. [Go to the installation page](https://dronebridge.github.io/ESP32/install.html)
2. Connect the ESP32 to your computer
3. Follow the steps presented by the tool
    1. Click Connect and wait for the tool to detect the ESP32`s chip
    2. Select the desired release of DroneBridge for ESP32
    3. The UI will automatically present you all with your board-compatible "flavours" of the release. If you are not sure just choose the standard one. You can read more about the `USBSerial` flavour in this Wiki. It is a special version that an ESP32, configured as a ground station, can use.
    4. Click "Flash" to install the firmware to your device
    5. Unplug and re-plug the ESP32 to properly restart the device


## Online Serial Flasher
This option requires no download of any additional tool and works on all platforms. However, it requires you to use Microsoft Edge or Chrome.  
For detailed instructions on the web-based tool [please refer to this page](https://espressif.github.io/esptool-js/docs/index.html).  

1. [Download the latest release of DroneBridge for ESP32 from github](https://github.com/DroneBridge/ESP32/releases) and extract the `esp32c3` folder
2. Navigate to [esptool-js](https://espressif.github.io/esptool-js/) using a Chrome-based browser like e.g Google Chrome or Microsoft Edge
3. Connect to the ESP32 serial device by clicking "Connect" and then selecting the previously determined serial device (e.g. COM4). The console should now show some output
4. Click "Erase Flash" and wait for it to finish (Chip erase completed ...)  
_This step may not be necessary for every new release but it prevents issues when updating the firmware to a newer version_
5. Click "Add file" till you have 4 entries
6. Upload the files `bootloader.bin`, `db_esp32.bin`, `partition-table.bin` and `www.bin` each into one entry
7. Specify the flash address for each entry according to the `flash_args` file that came with the release.
8. Click "Program" to flash/install the firmware to your ESP32 module  
An example is given here for release v1.4 and an **ESP32C3**:  
<img src="https://github.com/user-attachments/assets/84e55b8b-90e6-4154-9efb-43f68e417054" width="800">


## ESP-Tool (console)

1. [Install esptool.py via pip](https://docs.espressif.com/projects/esptool/en/latest/esp32)    
In windows use `python -m esptool ...` instead of `esptool.py ...` with the follownig commands 
2. Erase the flash first with `esptool.py -p COM4 erase_flash` (may not be necessary with all releases, but prevents issues)
3. Change to the extracted esp32c3 folder (the pre-compiled release files of DroneBridge for ESP32 you downloaded from github)
4. Run the flashing command that came with the release binaries for the esp32c3. **It may** look something like:  
`esptool.py -p (PORT) -b 115200 --before default_reset --after hard_reset --chip esp32c3  write_flash --flash_mode dio --flash_size 2MB --flash_freq 80m 0x0 bootloader.bin 0x8000 partition-table.bin 0x10000 db_esp32.bin 0x110000 www.bin`

[Look here for more detailed information](https://github.com/espressif/esptool)

# Unofficially Supported Boards

Run the command specified with the release binary and for your board using `esptool.py` erase the flash first by running `esptool.py -p <port> erase_flash`.
Alternatively, you can follow the guide for the web-based serial flasher.
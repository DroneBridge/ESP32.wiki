# General
You have three options to flash/install DroneBridge for ESP32 to your device.

1. [Use the Online Serial Flasher](#Online-Serial-Flasher)
2. [Use the official espressif python-based tool esptool.py](#esp-tool-console) 
3. [Windows only: Use flash download tools](#esp-tool-gui---windows-only)

In any case go and conduct the following steps first:

1. Connect the ESP32 via USB to your computer
2. [Determine the serial port number](https://www.pololu.com/docs/0J67/4.5) e.g. via the Windows Device-Manager - in this example it will be COM4
3. [Download the latest release of DroneBridge for ESP32 from github](https://github.com/DroneBridge/ESP32/releases) and extract the `esp32c3` folder
4. Choose any of the below options in order to flash the pre-compiled firmware

## Online Serial Flasher
This options requires no download of any additional tool and works on all platforms. However, it requires you to use Microsoft Edge or Chrome.  
For detailed instructions on the web-based tool [please refer to this page](https://espressif.github.io/esptool-js/docs/index.html).  

1. Navigate to [esptool-js](https://espressif.github.io/esptool-js/) using a Chrome-based browser like e.g Google Chrome or Microsoft Edge
2. Connect to the ESP32 serial device by clicking "Connect" and then selecting the previously determined serial device (e.g. COM4). The console should now show some output
3. Click "Erase Flash" and wait for it to finish (Chip erase completed ...)  
_This step may not be necessary for every new release but it prevents issues when updating the firmware to a newer version_
4. Click "Add file" till you have 4 entries
5. Upload the files `bootloader.bin`, `db_esp32.bin`, `partition-table.bin` and `www.bin` each into one entry
6. Specify the address for each entry according to the `flash_args` file that came with the release.
7. Click "Program" in order to flash/install the firmware to your ESP32 module  
An example is given here for release v1.4 and an **ESP32C3**:  
<img src="https://github.com/DroneBridge/ESP32/assets/24637325/98c00a20-f355-419c-b382-ebf7de634e43" width="800">


## ESP-Tool (console)

1. [Install esptool.py via pip](https://docs.espressif.com/projects/esptool/en/latest/esp32)    
In windows use `python -m esptool ...` instead of `esptool.py ...` with the follownig commands 
2. Erase the flash first with `esptool.py -p COM4 erase_flash` (may not be necessary with all releases, but prevents issues)
3. Change to the extracted esp32c3 folder (the pre-compiled release files of DroneBridge for ESP32 you downloaded from github)
4. Run the flashing command that came with the release binaries for the esp32c3. It may look something like:  
`esptool.py -p (PORT) -b 115200 --before default_reset --after hard_reset --chip esp32c3  write_flash --flash_mode dio --flash_size 2MB --flash_freq 80m 0x0 bootloader.bin 0x8000 partition-table.bin 0x10000 db_esp32.bin 0x110000 www.bin`

[Look here for more detailed information](https://github.com/espressif/esptool)

## ESP-Tool (GUI - Windows only)

1. [Get it here](https://www.espressif.com/en/support/download/other-tools?5)
2. Erase the flash of the ESP32 before flashing a new release\
   ![ESP32 erase flash with flash download tools](https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/ESP32Flasher_Erase.PNG)
3. Select the firmware, bootloader & partition table and set everything as specified for your board in the file `flash_args`.  
**The below options are only valid for ESP32 (not C3)**
   ```shell
    0x8000 partition_table/partition-table.bin
    0x1000 bootloader/bootloader.bin
    0x10000 db_esp32.bin
    0x110000 www.bin
   ```
   ![ESP download tool configuration](https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/ESP32Flasher.png)
3.  Hit Start and power cycle your ESP32 after flashing

# Unofficially Supported Boards

Run the command specified with the release binary and for your board using `esptool.py` erase the flash first by running `esptool.py -p <port> erase_flash`.
Alternatively, you can follow the guide for the web-based serial flasher.
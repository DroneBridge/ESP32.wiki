# General

**The voltage level of the ESP32 UART is 3.3V!**  
Make sure your flight controller also uses 3.3V. Pixhawk flight controllers do have a 3.3V UART by default and a 5V power supply line. These flight controllers will not cause any issues.

# Wiring to the Flight Controller

## Officially Supported Boards

### Official DroneBridge for ESP32 Board

Easy! Just connect the board to your flight controller using the provided cable.   
In case you are not using the standard Pixhawk telemetry connector see the reference for the output here:

<img alt="Official ESP32 board for DroneBridge for ESP32 drawing telemetry connector pinout" src="https://github.com/DroneBridge/ESP32/blob/master/wiki/drwdb_esp32c3_hw_11_pinout.png" width="800"></img>

### XIAO ESP32C3

You can use any of the available pins for connecting your flight controller **except for the TX & RX labelled pins and GPIO9 (D6, D7, D8 & D9)**.  
The below image shows an **example** on how to connect to the pixhawk telemetry port.

![XIAO ESP32C3 to pixhawk wiring](https://raw.githubusercontent.com/DroneBridge/ESP32/master/wiki/Pixhawk_wiring.png)

* Connect the pixhawk telemetry TX pin to a free the ESP32C3 pin (except for the pins D6, D7, D8 & D9) - **note the GPIO number**, not the D#!
* Connect the pixhawk telemetry RX pin to a free the ESP32C3 pin (except for the pins D6, D7, D8 & D9) - **note the GPIO number**, not the D#!
* Connect the pixhawk telemetry GND pin to ESP32C3 GND pin
* Connect the pixhawk telemetry 5V out pin to ESP32C3 5V pin

## Generic ESP32 Boards

You can use any of the available pins for connecting your flight controller/UART **except for the TX & RX labeled pins of your dev. board**.      
The reason for that is that most boards are using the TX & RX labelled pins for the default flashing/debugging UART of the ESP32. These pins will output debugging information and allow to flash the firmware. The DroneBridge for ESP32 firmware is not configured to re-assign that UART. Your device will crash if you choose them anyways.  

**Do also not use so-called "strapping pins", these pins are connected to the boot button and using them for I/O may result in unexpected crashes.** For the ESP32C3 the strapping pins are GPIO8 and GPIO9. For many other ESP32 chips GPIO0 is a strapping pin.  

**Beware of the GPIO numbers, board manufacturers often re-number their pins and the numbers do not match with the GPIO numbers!**

## UART Flow Control

To enable flow control you must wire two additional lines RTS and CTS. They cross over just like TX & RX. Any pin of the ESP32 (except for the TX & RX marked pins) can be used for RTS and CTS. Just choose one and make sure your board manufacturer did not connect it to the internal flash or USB port.  
**For the XIAO ESP32C3 board, this means: Do not choose D6 or D7.**

![UART HW flow control](https://github.com/DroneBridge/ESP32/assets/24637325/e3cd58cd-ae4c-41fd-bcfd-e36902d4acbc)

# Wiring for usage with a Ground Control Station (GCS)

When the ESP32 shall be connected to a GCS you have the following wiring options:    

## Offical DroneBridge for ESP32 Groundstation Hardware

Coming soon! Just connect via USB-C!

## Using an external Serial to USB adapter

Connect the FTDI adapter to the ESP32 and configure GPIO pins accordingly via the web interface

## Using the onboard USB-C connector (Officially supported boards only)

Flash the special version of DroneBridge for ESP32 ... More coming soon.


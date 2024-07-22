# General
Since there are so many options, only a small amount of boards can officially be supported.

# Officially supported boards
The following boards are officially supported and only these boards will receive support from the developer team.
These boards are very low in price, have everything you need and are also very small. Perfect for use on any drone.   

* [Official board for DroneBridge for ESP32](https://www.ebay.de/itm/116111278197) - spares from first and second batch, pre-installed and ready for use  
currently shipping to EU only - contact seller for non-EU shipping options
<img src="https://github.com/user-attachments/assets/b846e0fe-f966-4b4c-92cf-f9b43a82d690" alt="DroneBridge official board drawing" height="500"> 

## Other official options
* [Seeed Studio XIAO ESP32C3](https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html) + [External antenna](https://www.seeedstudio.com/2-4GHz-2-81dBi-Antenna-for-XIAO-ESP32C3-p-5475.html) for more range.


# Other Boards that might work as well but are not supported officially and will not receive any support from the main developer

Other non-tested boards that will likely work:
* AZDelivery DevKit C
* ESP32-C3-DevKitM-1
* TinyPICO - ESP32 Development Board - V2
* Adafruit HUZZAH32 – ESP32 Feather Board

Other ESP boards are very likely to work as well. You don't need any additional PSRAM. You will need a USB to serial adapter for flashing the firmware if your ESP32 board does not come with one. Follow the instructions of the board manufacturer when it comes to wiring the power supply lines. Some modules do not like an external 5V power input connected in addition to a USB at the same time.

The following ESP32 chips are supported:
* ESP32
* ESP32S2
* ESP32S3
* ESP32C3

Almost any board featuring one of these chips should work. See the wiring and flashing instructions on how to use the unofficially supported options
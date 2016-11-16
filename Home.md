*Please follow this link for the ESP8266 Arduino core github page:*
[https://github.com/esp8266/Arduino](https://github.com/esp8266/Arduino)

*Please follow this link for the ESP8266 wiki:*
[https://github.com/esp8266/esp8266-wiki/wiki](https://github.com/esp8266/esp8266-wiki/wiki)

# About the ESPExtra
It is based on the ESP8266-12 WiFi module with two MCP23S17s and an MCP3008 IC, providing 32 digial GPIOs, 9 analog inputs, and 3 native (ESP) GPIOs primarly acting as SPI CS pins.
The general idea behind this project is to have an ESP8266-based module with many general IO pins, and optionally extra SPI connections.

*You can access the source for it on the "espextra" branch here:*
[https://github.com/Hubberthus/ESPExtra/tree/espextra](https://github.com/Hubberthus/ESPExtra/tree/espextra)

Pros:
* 32 digital GPIO pins, each can be set individually as output/input/input-pullup, with interrupt callbacks for inputs
* 8 additional analog inputs
* The analog input on the ESP can also be used, has a voltage divider on the module
* All these above operate on 3V3 level
* The SPI ICs are fast, can be used for general applications

Cons:
* SPI communication itself is fast, but on ESP8266 it can only be done in a blocking way. No other code can run while an SPI transaction is ongoing. User SPI libraries need to disable all interrupts for a transaction, and setup the SPI at the beginning.
* A big drawback is the usage of many pins. The MCP23S17 also using an interrupt pin reduces the number of free GPIOs on ESP to 3.
* This kicks out some other interfaces which use the same pins.
* Since SPI is kind of "forced" this way, the 3 remaining GPIOs on the ESP are meant to be used as CS pins. You can't use a GPIO on the MCP23S17 as CS pin, because changing that pin requires SPI communication, causing a conflict.

All-in-all, this project looks like not-the-greatest-idea-of-the-world. And not just because ESP32 has more pins to begin with, and more speed, memory, Bluetooth, etc... But if you look at the cons above, there is a lot to do to get this right.

I intend to do something similar for the ESP32 module as well, having even more possibilities, but before I can make that happen, ESPExtra is a very good starting point. Especially when I have a really good base for the Arduino environment.
I am very grateful to everybody who contributed to that!
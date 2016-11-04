Here you find the detailed hardware information and sources: schematics and board layout for different versions.

### Version 0.1.1

Based on a NodeMCU V1.0, this is an initial design. The 3V3 regulator on the NodeMCU can't provide enough power for all ICs, and the ESP will sometimes stop and reset by WDT. To bypass this I've added a small capacitor between EN and 3V3 pins of the NodeMCU. (It isn't on the schematic, I don't consider a workaround as a part of the plan)

All digital GPIOs and analog inputs are working on 3V3 level! When giving 5V to the MCP23S17, it needs at least 4V for 'high' state. It won't work with the ESP8266.

Parts used:
* NodeMCU V1.0
* MCP23S17 (2 pcs)
* MCP3008
* 10k resistor
* 100 ohm resistor
* diode
* 10 uF polarized capacitor
* LED

(I'm not sure yet about the capacitor. The MPC23S17 ICs will need good timing for startup/reset)

Schematic:
[[https://github.com/Hubberthus/ESPExtra/blob/espextra/variants/espextra/ESPExtra-0.1.1.png]]

My ugly little stripboard version:

[[https://github.com/Hubberthus/ESPExtra/blob/espextra/variants/espextra/ESPExtra-0.1.1-stripboard.jpg]]

The LED is the D0 (LED_BUILTIN), works great with the blink example for ESP8266.
All digital GPIO-s and analog inputs from the MCPs are accessible.
I should put headers also for 3V3, GND, and the SPI pins.

Eagle sources:

[[https://github.com/Hubberthus/ESPExtra/blob/espextra/variants/espextra/ESPExtra-0.1.1.sch]]

[[https://github.com/Hubberthus/ESPExtra/blob/espextra/variants/espextra/ESPExtra-0.1.1.brd]]
Here you will find the detailed hardware information, and sources: schematics and board layout for different versions.

For now, I only have a breadboard, acting as a v0.1.
I am soon going to build a better breadboard, without the spaghetti-feeling, so for now I'm just writing down what I've done on my breadboard.

Parts used:
* NodeMCU V1.0
* MCP23S17 (2 pcs)
* MCP3008
* 4k7 resistor (2 pcs)

(For a mysterious reason I need to have an additional 220 ohms resistor to pull up the EN pin to 3V3 on the NodeMCU. It has by default a 12k resistor there on the board, but recently it started to randomly freeze and reset by the wdt. I noticed that it I pull up the EN with a small resistor, it works like charm...)

1. All MCP ICs are powered with the NodeMCU's 3V3 and GND pins. Also, the VREF on MCP3008 is connected to 3V3.
2. The 2 MCP23S17s RESET pins are connected to 3V3. (I think maybe a pullup resistor should be here) I do the reset by hand every time, pulling down these pins, then up, and then pushing the reset button on the NodeMCU.
3. All MCP ICs' SPI pins are connected to the NodeMCU's HSPI pins: MOSI, MISO, SCK (for now using 3V3, just to keep it simple).
4. The 2 MCP23S17s' CS pins are both connected to the NodeMCU's D8 pin.
5. The MCP3008's CS pin is connected to the NodeMCU's D4 pin.
6. The NodeMCU's D1 pin is pulled up with 4k7 to 3V3. Also, this pin is connected to both MCP23S17s' INTA pins.
7. One MCP23S17's address pins are connected to GND. The other MCP23S17's A0 pin is pulled up with a 4k7 resistor to 3V3, the other address pins are connected to GND.

That's it! When I will have a good schematics, I will upload it instead of this how-to-assemble list.
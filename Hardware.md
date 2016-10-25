Here you find the detailed hardware information and sources: schematics and board layout for different versions.

### Version 0.1

Based on a NodeMCU V1.0, this is an initial design.

Parts used:
* NodeMCU V1.0
* MCP23S17 (2 pcs)
* MCP3008
* 4k7 resistor (2 pcs)
* 910 resistor
* 470 resistor
* diode (2 pcs)
* 10 uF polarized capacitor (2 pcs)

(I'm not sure yet about the capacitors. The MPC23S17 ICs will need good timing at startup/reset)

Schematic:
[[https://github.com/Hubberthus/ESPExtra/blob/espextra/variants/espextra/ESPExtra-0.1.png]]

Eagle sources:

[[https://github.com/Hubberthus/ESPExtra/blob/espextra/variants/espextra/ESPExtra-0.1.sch]]

[[https://github.com/Hubberthus/ESPExtra/blob/espextra/variants/espextra/ESPExtra-0.1.brd]]
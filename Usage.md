# Basic usage

The ESPExtra is integrated into the Arduino core, expanded functionalities can be easily accessed through standard Arduino functions. For example "digitalWrite(LED_BUILTIN, HIGH)" will work as expected.

**Important! Use the following constants instead of pin numbers:**
* D0 - D31 when accessing digital I/O pins, (LED_BUILTIN/BUILTIN_LED is D0)
* A0 - A8 for the analog input pins,
* MISO + MOSI + SCK + CS_0/CS_1/CS_2 for SPI,
* SDA + SCL for I2C (These pins are actually the same as CS_0 and CS_1, respectively!)

Using pin numbers can cause fatal errors. Not only you can conflict with the GPIO expansion, but accidentally with the ESP's SPI flash interface as well.
To avoid this, the safest choice is using the constants.

For detailed information about different topics, see the child pages here.
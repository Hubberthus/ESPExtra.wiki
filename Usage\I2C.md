Fortunately not all of the native ESP pins are used up, so 2 pins can be used for I2C.

These are the SDA and SCL, which are exactly the same pins as CS_0 and CS_1, respectively.

This means that if you decide to use I2C, only one CS pin is left for an SPI device.
If this is OK for you, then I2C can be used normally.
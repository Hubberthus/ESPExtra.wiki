3 user SPI devices can be connected to the bus using CS_0, CS_1 and CS_2 pins. Note that CS_0 and CS_1 are also the default SDA and SCL pins for I2C.

**Important! GPIO expansion is based on SPI. Do not turn off SPI, set it to slave mode or use the SS pin!**

Unfortunately DMA for SPI is not supported in master mode on ESP8266. This results in trouble when trying to use multiple devices.
* There is no interrupt which could tell an end of a transfer, so a blocking loop has to be used.
* The user has to set the CS pin manually, a potential source of error if an interrupt comes in during a transfer and opens another CS pin.

Because of these, SPI transfers should be done in small and fast bursts, avoiding too long blocking loops. Also, interrups needs to be disabled just before a transfer, and enabled after it, ensuring that only one line is open at a time.

Multiple devices can use multiple setups (speed, order, etc.). Before every transaction the setup should be done. Otherwise communication could fail.

So a transaction should always look like:
* Save interrupt state and disable them.
* Setup the parameters.
* Open the CS line.
* Do the SPI read/write, wait until it is done. If a read was done, save the result.
* Close the CS line.
* Restore interrupt state.

Most of the SPI libraries use these steps, except the interrupt part, and maybe the setup. Which is good if you have only one device on the line, but SPI was not designed for that.

Please ensure that the library you use for your device does these steps correctly.

For example, with the internal SPI library the following is good:

    #include <SPI.h>
    
    SPISettings settings = SPISettings(100000, MSBFIRST, SPI_MODE0);
    
    void setup() {
      pinMode(CS_0, OUTPUT);
      digitalWrite(CS_0, HIGH);
    }
    
    void loop() {
      SPI.beginTransaction(settings);
      digitalWrite(CS_0, LOW);
      SPI.write(42);
      digitalWrite(CS_0, HIGH);
      SPI.endTransaction();
    }

_Note: There is no need for 'SPI.begin()' and 'SPI.end()'. They can be used, but have no actual effect. The SPI library included does the setup and interrupt handling with its 'transaction' functions._
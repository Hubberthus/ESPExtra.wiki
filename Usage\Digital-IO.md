32 digital I/O pins are available through the expansion. They can be accessed via the D0 - D31 constants.

_Note: D0 is the builtin LED, so it is the same as LED_BUILTIN and BUILTIN_LED constants._

These use the SPI GPIO expander ICs, so the access to them uses up more time than the ESP's native pins.
If you need more speed, CS_0 (or SDA), CS_1 (or SCL) and CS_2 can be used as native digital I/O pins, if you don't need them for SPI or I2C.

## Available commands for expanded digital I/O pins

### pinMode(pin, mode)

Works with the following modes:
* OUTPUT
* INPUT
* INPUT_PULLUP

_Note: Default mode is INPUT for all pins._

Example:
`pinMode(D2, INPUT_PULLUP);`

### digitalRead(pin)

Returns HIGH or LOW, according to the pin's value.

Example:
`Serial.println(digitalRead(D16));`

### digitalWrite(pin, value)

Sets the pin to HIGH or LOW, if the pin is set to output mode. If used on an input pin, it will enable/disable the internal pullup resistor, according to the value. (HIGH=enable, LOW=disable)

Example:
`digitalWrite(D5, LOW);`

### analogWrite(pin, value)

**Expanded I/O pins only!**

Sets the pin to output mode, and activates PWM for it.
Value can be in range: 0 - 255

_Note: If there is at least one PWM pin active, timer1 of ESP will be used for it! Using timer1 for other things in parallel with this will cause unpredictable results. Also, please consider that using an expanded GPIO pin requires SPI communication with the expander IC. Using PWM means lots of SPI communication._

Example:
`analogWrite(D23, 125);`

### attachInterrupt(pin, userFunc, mode)

Activates interrupt handling for given pin. The user function will be called when the interrupt on the pin happens.
The pin must be an input pin, otherwise nothing will happen.

Works with the following modes:
* CHANGE
* FALLING
* RISING
* ONLOW
* ONHIGH

### detachInterrupt(pin)

Deactivates interrupt for the given pin.
9 analog inputs can be used, A0 as the ESP's builtin analog input, and A1 - A8 as the expanded analog inputs. All of them have 10 bit resolution.

As you can guess, using A0 is faster than the others, because it doesn't need any SPI communication.

## Available commands for expanded analog input pins

### analogRead(pin)

Reads the analog pin and returns a 10 bit value.

Example:
`Serial.println(analogRead(A3))`
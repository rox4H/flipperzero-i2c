# I2C Screens

A native GPIO utility for testing and controlling I2C LCD and OLED displays directly from Flipper Zero.

## Features

- I2C scanner and configurable display profiles.
- Text, character and pixel tests, including checkerboards, lines and scrolling.
- Display power, backlight, contrast, cursor and inversion controls where supported.
- I2C communication diagnostics with success and error counters.
- Custom text and 5x8 glyph editor.
- Configurable LCD backpack pin mapping and backlight polarity.
- Restoration of a defined idle display state on disconnect or exit.

## Hardware requirements

A compatible I2C LCD or OLED display and four GPIO connections: GND to pin 18, VCC to 3.3 V (pin 9) for compatible modules, SCL to C0 (pin 16) and SDA to C1 (pin 15). Use 3.3 V I2C logic, appropriate pull-ups and level shifting where required.

Tested on a PCF8574 16x2 LCD at address 0x27. MCP23008, ST7032, SSD1306 and SH1106 profiles remain experimental. Select the actual controller before connecting. ACK indicates bus communication, not that every pixel works.

[Source code and documentation](https://github.com/rox4H/flipperzero-i2c)

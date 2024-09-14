Sourced from Adafruit industries, [Please check out the original unmodified source](https://learn.adafruit.com/tlc5947-tlc59711-pwm-led-driver-breakout/programming)

#### Adafruit_TLC59711(uint8_t n, uint8_t c, uint8_t d);
Call the constructor to create an instance of the TLC59711 PWM breakout driver.

- n = Number of Drivers (>1 if the drivers are chained)
- c = Clock Pin
- D = Data Pin

#### Adafruit_TLC59711(uint8_t n);
Alternate consturctor for hardware SPI. Assumes hardware SPI pins for MOSI and SCK.

#### boolean begin(void);
Call begin just once in your setup() function to initialize the devices.

#### void setPWM(uint8_t chan, uint16_t pwm);
Call this to set the PWM level for a channel.

- chan = Channel
- pwm = PWM level (0 = minimum, 65535= maximum)

#### void setLED(uint8_t lednum, uint16_t r, uint16_t g, uint16_t b);
Call this to set the RGB value for a group of 6 channels

- lednum = LED number (channel number of the "red" pin divided by 3)
- r = red level
- g = green level
- b = blue level

#### void setLEDw(uint8_t lednum, uint16_t r, uint16_t g, uint16_t b, uint16_t cw, uint16_t ww);
Call this to set the RGB + CCT values for a group of 6 channels

- lednum = LED number (channel number of the "red" pin divided by 3)
- r = red level
- g = green level
- b = blue level
- cw = cold white level
- ww = warm white level

#### void setextra(uint8_t lednum, uint16_t i);
Call this to set the unused 6th channel

- lednum = LED number (channel number of the "red" pin divided by 3)
- i = red level

#### void getLED(uint8_t lednum, uint16_t r, uint16_t g, uint16_t b);
Call this to get the RGB + CCT values for a group of 6 channels

- lednum = LED number (channel number of the "red" pin divided by 3)
- r = red level
- g = green level
- b = blue level
- cw = cold white level
- ww = warm white level

#### void write(void);
Call this after every change to write the new PWM levels to the device.

#### void setBrightness(uint8_t bcr, uint8_t bcg, uint8_t bcb);
Call this to set the brightness of the R G and B channel separately

- bcr = brightness level of the red channel (0-127)
- bcg = brightness level of the green channel (0-127)
- bcb = brightness level of the blue channel (0-127)

#### void simpleSetBrightness(uint8_t BC);
Call this to set the brightness of all channels at once

- BC = brightness level (0-127)
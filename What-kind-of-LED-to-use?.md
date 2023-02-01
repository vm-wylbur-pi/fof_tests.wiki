There are a lot of choices. There are four variables:

1) number of data connections, either 1 signal (used in WS2812Bs, aka [Neopixels](https://github.com/adafruit/Adafruit_NeoPixel)); or signal+clock (used in APA102 and similar, aka [Dotstars](https://github.com/adafruit/Adafruit_DotStar)). 

2) the speed at which data can be written to the strand, i.e., the baud rate. Neopixels are 800Kbs, while Dotstars are mostly 4Mbs (some clones are faster). 

3) the speed of pulse width modulation (PWM), i.e., the speed at which a pixel is shifted among similar colors or brightnesses to form a blended look. Neopixels are 400Hz, while Dotstars vary from 2KHz - 20KHz, depending on the clone type. PWM tends to be visible (and annoying) to human eyes when it is slower than 200Hz, and some people can sense it up to 2KHz. 

4) the LED's brightness at max. This isn't important to us, but the Dotstars are generally brighter than the Neopixels. 

I am currently testing a lot of different LED types. The WS2812Bs are cheaper and far easier to find, so unless a Dotstar variant is clearly better, we'll go with the WS2812Bs. As of 2023.02.01, testing continues. 

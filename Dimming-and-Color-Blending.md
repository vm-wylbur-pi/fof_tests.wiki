Dimming is hard. LEDs have a weird relationship between voltage and brightness, and worse, the independent R, G, and B LEDs have different luminosities (which can be fixed by [color correction](https://github.com/FastLED/FastLED/wiki/FastLED-Color-Correction) but the software has to know how to do it). Furthermore, in the protocol to write to these 8-bit LEDs, there are only 5 bits to define the brightness. It's possible to use software to interpolate between discrete brightnesses ("dither"), but that requires a framerate > 400 fps or is perceptibly flickering. Micropython can't do it, but FastLED can. Here's [an example](https://www.youtube.com/watch?v=1-_JtRl2ks0) of FastLED's color dithering (make sure to turn the sound off). 

Dithering also works for dimming: in this case, we're essentially dithering between the original color and black. 

Here are a few takes using FastLED. With APA102 LEDs and [a simple FastLED example](https://github.com/marmilicious/FastLED_examples/blob/master/fadeToBlackBy_example2.ino), I get ~2600 fps. This example is not particularly smooth. 

Running a slightly [less simple example](https://github.com/marmilicious/FastLED_examples/blob/master/gamma_correction.ino), I get 2600-2900 fps. This one is as smooth as I've seen. The gamma correction probably isn't that hard to port to python, but the dithering and color correction might be. 


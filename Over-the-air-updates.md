We need some kind of over-the-air update functionality for the flowers.  There's no way we can manage walking around to 150 of them with a usb cable to distribute a bugfix.

## How it works

Full details are in the [technical docs from Espressif on how OTA works](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/ota.html).  Here's my paraphrase:

It's pretty cool, works kind of like double-buffering for graphics, with two different app partitions (A and B), plus a tiny state partition that keeps track of which is the live one.  There's a small boot loader that reads this state partition and chooses which of the two apps to pass control to.

For this discussion say that A is currently live.  All versions of the app have a listener in the main loop that pays attention for an incoming new app upload (I don't know how; it's probably a simple socket).  When one arrives, it's written to the not-currently-live partition (this would be B), then the state partition is updated to switch the live partition, then the esp32 reboots, and the boot loader selects B and you're running the new app.

But the cool part is the capacity for rollback.  The state partition, in addition to recording which app partition is live, records whether it has successfully started up yet. When the new app arrives over the air, app A updates the state to say that B is live but hasn't started successfully yet.  When B boots, one of the very first thing the app does is check the state partition, notice that it's starting for the first time, and record (in the state partition) that the first startup attempt has begun.  Then the app continues to run, and at some point later (after startup is finished), it records that the startup was successful.  Now we're on a new live app.  If the startup-was-successful state is never written, then the next time the esp32 boots, this tried-to-start-but-didn't finish state is noticed, and the last good app (app A) will start instead, and the error reported.  Since A is a good app, it can listen for OTA updates.

## Our set-up so far

I have OTA working for now using the standard instructions on platformio. I used

 * The [standard esp32 ArdiunoOTA.h library](https://github.com/espressif/arduino-esp32/tree/master/libraries/ArduinoOTA) which was included in platformio
 * This [basic OTA starter code](https://github.com/espressif/arduino-esp32/tree/master/libraries/ArduinoOTA/examples/BasicOTA) suggested in [the platformio OTA docs](https://docs.platformio.org/en/latest/platforms/espressif32.html#over-the-air-ota-update)

To send a new app, I run

```
pio run --target upload --upload-port FLOWER_IP_ADDRESS
```

This works because PlatformIO knows how to speak the protocol that the `ArduinoOTA.h` library uses to receive OTA updates. I presume the Aduino development environment has similar support. I think things will stay easy as long as we stick close to this standard usage pattern. And I think the standard usage pattern will suffice.

## Beyond the basics

I don't see much we'll need beyond what's already working.  Maybe some kind of version numbering, which will be included in the flower's status heartbeat message.  But this wouldn't need to interact with the OTA library, I expect.

### Making it work with multitasking

This is not yet tested.  It will be necessary for the layer where we start up separate tasks on different cores at different priorities happens within the app unit that is sent for OTA.  I don't know if that's possible.  Also, we'll need to make sure that all the deadlock-risky stuff of starting the different tasks happens before the app is marked as successfully started.

### Making it work for 150 flowers at once

For one flower, it takes about 20 or 30 seconds to do the update.  I hope this will be parallelizable, since the platformio tools are all cli. It may depend on how stateful this OTA upload process is. It could take some fiddling. 
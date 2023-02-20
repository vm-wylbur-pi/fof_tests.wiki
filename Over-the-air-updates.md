We need some kind of over-the-air update functionality for the flowers.  There's no way we can manage walking around to 150 of them with a usb cable to distribute a bugfix.

 * Arduino has an OTA firmware
    * [main site](https://github.com/JAndrassy/ArduinoOTA)
    * [tutorial project](https://lastminuteengineers.com/esp32-ota-updates-arduino-ide/)
   
The idea is that you load the OTA firmware once via the wire, with an AP ssid and password hard-coded.  This new program periodically checks for a new sketch.  You make sure that the sketch you send always includes the OTA listener in addition to the functionality.  I'm not sure how low-level this goes (can we set up multiple RTOS tasks?), but it looks very nice.  This is a strong point in favor of using standard Wifi for [Networking]
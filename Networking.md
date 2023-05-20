## FTP

We can make some utility programs wrapping these, but for now, I want to capture the basic functionality.

Get a listing of the sound files in the root directory of the SD card

```
﻿/usr/local/opt/tnftp/bin/ftp ftp://fof:fof@192.168.1.207 <<EOF
cd SD
dir *.wav
bye
EOF
```

Upload a file to the root of the SD card on a flower

```
﻿/usr/local/opt/tnftp/bin/ftp ftp://fof:fof@192.168.1.207 <<EOF
binary
put /Users/jeff/Documents/fof-wav-files/other-gettysburg.wav SD/other-gettysburg.wav
bye
EOF
```

Connect to a flower's FTP server, getting an interactive FTP prompt, for ad hoc work:

```
﻿/usr/local/opt/tnftp/bin/ftp ftp://fof:fof@192.168.1.207
```





The esp32 supports several networking protols.  [Main docs here](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/index.html).  We considered the low-level ESP-NOW (see the bottom of this page), but it looks mostly like a complexity/power tradeoff, and the power demands of WiFi are probably not too big.


## Wi-Fi

This would probably be the simplest approach.  If I simply put the controller and all the flowers onto a single wireless network, then a bajillion possibilities become possible, including any other protocol like UDP or [MQTT](https://randomnerdtutorials.com/what-is-mqtt-and-how-it-works/).

The biggest potential downside I can think of would be power consumption, but as far as I can tell, this scales with transmitting data, so maybe it's manageable?. It could be possible that the flowers will transmit very little and/or the actual power used will be small compared with the drain from the lights or the battery, so this isn't an issue.

The esp32 system has a [full wi-fi implementation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/esp_wifi.html).  it also has libraries for credential provisioning (SmartConfig, WiFi Easy Connect), but I think these won't be needed.  We can include the AP name and password in the flower firmware; this seems like a minor thing not to have configurable.

### Access Point

  * The Raspberry Pi is the Access Point

    This is a fairly straightforward configuration on a linux rpi using either the built-in wifi chip or a usb network interface (which may be nice since you can attach antennas to it).  You can also add an external antenna to pi nano 2w if you want to do some [fun soldering](https://www.tomshardware.com/news/raspberry-pi-zero-2-w-external-antenna-mod).  The AP configuration uses standard Linux tools like [hostapd](https://learn.sparkfun.com/tutorials/setting-up-a-raspberry-pi-3-as-an-access-point/all) or [this tutorial](https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/install-software).  The number of hosts shouldn't be a problem - even the pi zero should be powerful enough to handle simple communications to hundreds of devices (although it may be necessary to [disable power-saving](https://www.heelpbook.net/2021/raspberry-pi-4-preventing-wifi-module-to-go-to-sleep-mode/) to avoid the module going to sleep).  Running the AP on the pi itself makes it possible to access data about hosts on the network via the pi's DHCP server.

  * Separate router

    This would keep things pretty standard, and easiest.  The RP and each flower just connect to it in a standard way.  Maintenance laptop could connect as well, in order to shell into the RP. It would also be the highest-power option.  Everything bit of data would need to be transmitted twice, once to the router, then a second time to it's destination.

### Power

How much power does a router need? (some googling suggests that typical routers draw 2-10 watts)  Is it feasible to use a battery for this?  Some camping batteries on Amazon that cost $200-$300 say they hold 300 Wh of energy.  So that might be feasible, though I'm not sure if it's feasible to charge one in a day.

I read that lower frequencies use less power. We won't need much range, and there won't be any obstacles.  But I have no idea what other interference might be out there.  With 150 hosts, should we spread them out over different channels (and is that even possible)?


## ESP-NOW

This is connectionless (so maybe quick and easy).  [These docs](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/esp_now.html) say that

> It is especially useful for small IoT networks, latency sensitive or power sensitive applications (such as battery operated devices) and for long-range communication between devices (hundreds of metres).

 
### Peering

It seems to require peering, with a maximum of 20 peers.  That might work if each flower has one peer (the controller), but the controller can have unlimited peers.  If we need to bridge (use another esp32 just for networking, then the 20-peer limit may bite. We'd have to rotate the peering, which might defeat the purpose of connectionless-ness

[Docs for `ESPNow.recv`](https://micropython-glenn20.readthedocs.io/en/latest/library/espnow.html#espnow.ESPNow.recv) say that it will

> Wait for an incoming message and return the mac adress of the peer and the message. Note: It is not necessary to register a peer (using add_peer()) to receive a message from that peer.

This sounds great.  At first look, each flower could start up esp-now, and listen continuously and connectionlessly.  No pre-configuration of credentials needed.  The MCP broadcasts a "wake-up" message. The flower responds, sending its own MAC address.  Future messages can be sent straight to that flower.  This would require the controller speaking esp-now, which might be tough, since I don't know if it's implemented anywhere outside the esp32 libraries. We may need to implement the protocol in python.


Here's [a project where an extra esp32 is used as a WiFi <-> esp-now bridge](https://randomnerdtutorials.com/esp32-esp-now-wi-fi-web-server/).  Seems pretty close to what I wanted.  But the 20-peer limit might bite.

Other thoughts

 * Maybe the MCP needs to know the mac address of each of the flowers.  Maybe there's a broadcast MAC address that works.
There is a [micro-python library for ESP-NOW](https://micropython-glenn20.readthedocs.io/en/latest/library/espnow.html).  Here are [pre-compiled micropython images which include espnow](https://github.com/glenn20/micropython-espnow-images) (it's not included by default)

 * Alternative esp-now library](https://development.pycom.io/firmwareapi/pycom/network/espnow/)

 * [A well-documented project that used esp-now.](https://circuitcellar.com/research-design-hub/design-solutions/using-esp-now-protocol-part-1/) The controller is also an esp32
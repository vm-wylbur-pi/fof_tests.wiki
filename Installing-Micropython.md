There's a nice (though Windows-specific) overview [here](https://gist.github.com/caseyanderson/6030e04ff59acafa6f016b45ff505c94)

1) We need [esptool.py](https://github.com/espressif/esptool). This can come from `pip3` or `conda`. This enables us to write to the ESP32 board, as well as inspect the board and find the port on our computer.

2) The code for micropython is [here](https://github.com/micropython/micropython). The only piece you really need here is `pyboard.py` (found in `tools/`). 

3) The binary for the microcontroller is downloaded from [this page](https://micropython.org/). It can be very confusing because there are so many boards. For the boards we have now, I think this binary works: `esp32-ota-20220618-v1.19.1.bin`, it's the raw binary. So first `esptool.py --chip esp32 erase_flash` then `esptool.py --chip esp32 write_flash -z 0x1000 /path/to/esp32-ota-20220618-v1.19.1.bin`. 

4) In the terminal, set the `PYBOARD_DEVICE` environment variable to your computer's serial connection to the board. (note you can find this with `esptool.py chip_id`) On my Mac, it's `PYBOARD_DEVICE=/dev/cu.usbserial-0001`, but on my linux box in the lab, it's `PYBOARD_DEVICE=/dev/ttyUSB0`. 

5) You can get a python REPL on the device with `minicom -D $PYBOARD_DEVICE -b115200`. 

6) Python scripts on a computer can be run with `pyboard.py path/to/script.py`. `print()` commands in the script are written to the terminal. 

7) there are a [variety of methods to install external libraries onto the microcontroller](https://github.com/micropython/micropython-lib). To install [micropython-dotstar](https://github.com/mattytrentini/micropython-dotstar), I used this: 
```
mpremote connect $PYBOARD_DEVICE cp path/to/library/file.py :/lib
```

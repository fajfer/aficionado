# Aficionado
ESP32 based system to control, maintain and monitor a humidor

Project of mine to get a grasp on embedded systems and Micropython

## Features
- Continuous monitoring of humidity
- Display humidor parameters on a screen
- Expose humidor metrics on HTTP endpoint

Nice to have in the future:
- Bluetooth to communicate with a mobile phone
- Manipulating a mechanism to open/close a humidor
- Running a fan

## My notes
Binary from [Micropython.org](https://micropython.org/download/ESP32_GENERIC/)
Tutorial from: [Micropython docs](https://docs.micropython.org/en/latest/esp8266/tutorial/network_basics.html)

Prerequisites:
```
pipx install esptool
pipx run esptool -p /dev/ttyUSB0 flash-id
```

Which greeted me with:
```
esptool v5.1.0
Connected to ESP32 on /dev/ttyUSB0:
Chip type:          ESP32-D0WD-V3 (revision v3.1)
Features:           Wi-Fi, BT, Dual Core + LP Core, 240MHz, Vref calibration in eFuse, Coding Scheme None
Crystal frequency:  40MHz
MAC:                34:5f:45:a8:3c:fc

Stub flasher running.

Flash Memory Information:
=========================
Manufacturer: 68
Device: 4016
Detected flash size: 4MB
Flash voltage set by a strapping pin: 3.3V

Hard resetting via RTS pin...
```

After downloading the binary I flashed it this way:
```
pipx run esptool -p /dev/ttyUSB0 --baud 460800 write-flash 0x1000 ESP32_GENERIC-20250911-v1.26.1.bin
```

Then, to run [REPL](https://docs.micropython.org/en/latest/esp8266/tutorial/repl.html):

```
sudo apt install picocom
sudo usermod -a -G dialout $USER
exec su -l $USER
```

And then, finally for interactive shell:
```
picocom /dev/ttyUSB0 -b115200
```
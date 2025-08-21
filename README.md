# STM32F0x Protected Firmware Reader with ESP32

This is a fork of racerxdl's stm32f0-pico-dump project which takes an stm32F0x and reads the firmware on a Level 1 Readout Protected chip. This fork simply allows for use with an ESP32 instead of the Raspberry Pi Pico, still using the Arduino framework.

This will **only** work for Level 1 Readout Protection, since it requires SWD active and Level 2 Readout Protection totally blocks it. It might work with other STM32 variants but haven't been tested (if you test a different series than STM32F0x let me know!)

# Usage

If you have an STM32 that has 32KB of flash memory, and you don't want to compile the program, I've provided already compiled firmware that you can just flash to the ESP32 and move to the Dumping Firmware step, as long as you use the default pins listed below.

The ESP32 pinouts are defined at [include/main.h](include/main.h) by default as:

```c
#define TARGET_RESET_Pin 18
#define TARGET_PWR_Pin 19
#define SWDIO_Pin 23
#define SWCLK_Pin 5
```

Since the ESP32 in my case wasn't able to power the STM32 with the GPIO pin, I used a 2N3906 transistor to connect provide the STM32 with proper power, but still allow for switching through the `TARGET_PWR_Pin` GPIO pin. I would recommend not trying to power the STM32 directly from a GPIO, instead use a proper switch and common ground.

If your STM32 target has different than 32KB flash memory, you should also edit in [main.cpp](src/main.cpp) the parameter `size`.

# Building it

For building it you need platform.io installed:

```bash
pip install platformio
```

Or check it out specifics for different platforms at https://platformio.org/

You can compile and flash the firmware to and ESP32 in one command:

```bash
pio run -t upload
```

If it doesnt automatically select the right device to flash to you can add the flag `--upload-port` to specify the correct device `(ex: /dev/ttyUSB0)`

_Or_ you can build the program and manually flash it with something like esptool using pio run without the `-t upload` flag:

```bash
pio run
```

The firmware (firmware.bin, partitions.bin, and bootloader.bin) will be placed in `.pio/build/esp32dev/`

# Dumping Firmware

You can use the `dump.py` script to finally dump the firmware to a file.

# Disclaimer

This work is heavily based on Johanes Obermaier paper [Shedding too much Light on a Microcontroller's Firmware Protection](https://www.aisec.fraunhofer.de/en/FirmwareProtection.html). I also used portions of its Proof of Concept to migrate this to a Raspberry Pi Pico and Platform.IO so I released in the same license as the original PoC: MIT.

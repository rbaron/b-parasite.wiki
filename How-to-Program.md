# Overview
Nordic's [nRF52840](https://www.nordicsemi.com/Products/nRF52840) system-on-a-chip (SoC) sits at the heart of b-parasites. It's an ARM Cortex M4, and it's programmed and debug via the [Serial Wire Debug (SWD)](https://developer.arm.com/architectures/cpu-architecture/debug-visibility-and-trace/coresight-architecture/serial-wire-debug) interface.

To flash our b-parasite firmware to the SoC, we need a SWD programmer.

# SWD programmers
[J-Link](https://www.segger.com/products/debug-probes/j-link/) debuggers are the most popular choice of SWD programmers. The [J-Link EDU](https://www.segger.com/products/debug-probes/j-link/models/j-link-edu/) and [J-Link EDU Mini](https://www.segger.com/products/debug-probes/j-link/models/j-link-edu-mini/) versions are good choices for hobbyists. You can find the EDU Mini on [Adafruit](https://www.adafruit.com/product/3571) for around $20.

For more in-depth information on how to program generic ARM SoCs with SWD, check out [this tutorial by SparkFun](https://learn.sparkfun.com/tutorials/arm-programming/all).

# Connections
You can choose to program the b-parasite while it's powered by its own CR2032 or by the SWD programmer itself.

## Using the SWD power supply
**MAKE SURE THE BATTERY IS REMOVED BEFORE YOU START!**
Four wires should be connected between the SWD programmer and b-parasite:
* Vcc - 3.3V power supplly
* GND - ground connection
* SWCLK - data clock
* SWIO - data

These pads are exposed on the b-parasite board as follows:

[[https://raw.githubusercontent.com/rbaron/b-parasite/main/img/wiki/swdpins.jpg]]

## Using a CR2032 Battery
Make sure the battery is in. Three wires should be connected between the SWD programmer and b-parasite:
* GND - ground connection
* SWCLK - data clock
* SWIO - data

The Vcc pin **should not** be connected, as the CR2032 cell is already powering the SoC. Connecting the Vcc in addition to the battery will likely damage the b-parasite, the battery or both.

## Soldering vs. Using Pogo Pins
For programming a few b-parasites, soldering wires to the pads is reasonable. For programming many b-parasites or constantly debugging them, I recommend one of these [Pogo pin clamp](https://twitter.com/rbaron_/status/1382226349088194560). The pads are spaced by the standard 2.54mm, which is the same spacing as the usual pin headers and most protoboards use.

# Configure, Build & Flash It
## Get the nRF5 SDK from Nordic
- Download the SDK from [here](https://www.nordicsemi.com/Products/Development-software/nrf5-sdk)
- Extract the SDK

## Configuring
The file `code/b-parasite/config/prst_config.h` holds the main configuration. The only required setting is the hardware version of your b-parasite. Set it by uncommenting the corresponding line in `prst_config.h`:
```C
// #define PRST_VERSION_1_0_X
// #define PRST_VERSION_1_1_X
#define PRST_VERSION_1_2_X
```

The version of your b-parasite hardware is printed on the board itself. For more information about different hardware versions, check out [this wiki page](https://github.com/rbaron/b-parasite/wiki/Hardware-Versions).

## Build the Code
Inside the b-parasite repo, go to `code/b-parasite`. Set the `SDK_ROOT` environment variable to the root directory of the nRF5 SDK you extracted in the previous step. Type `make`.

Example:
```bash
# In my case, the extracted nRF5 17.0.2 SDK lives in in ~/dev/nrf52/sdk/nRF5_SDK_17.0.2_d674dde.
% export SDK_ROOT=~/dev/nrf52/sdk/nRF5_SDK_17.0.2_d674dde
# Now we can build the code.
$ make
# ... (suppressed output)
Compiling file: pwm.c
Compiling file: rtc.c
Compiling file: shtc3.c
Linking target: _build/nrf52840_xxaa.out
   text	   data	    bss	    dec	    hex	filename
  29940	    612	   3104	  33656	   8378	_build/nrf52840_xxaa.out
Preparing: _build/nrf52840_xxaa.hex
Preparing: _build/nrf52840_xxaa.bin
DONE nrf52840_xxaa
```
## Flash It!

### Flash the SoftDevice
Nordic's SoC Bluetooth Low Energy capabilities are usually implemented via their [SoftDevices](https://infocenter.nordicsemi.com/topic/ug_gsg_ses/UG/gsg/softdevices.html). These are binary blobs that ship together with their SDK. They need to be flashed independently from our firmware.

This only need to be done once. The `make flash_softdevice` command will take care of it:

```bash
$ make flash_softdevice
```
### Flash the Firmware
In the previous steps, we built the file `_build/nrf52840_xxaa.hex`. Typing `make flash` will flash it to the b-parasite via the SWD programmer:

```bash
$ make flash
```

# Deep Sleep & The Reset Trick
The procedure above is usually enough and works reliably for new, never-flashed boards. Once you flash a b-parasite firmware, the board will spend most of it's time in deep sleep, a state in which it doesn't seem to respond to SWD commands.

To overcome this, one strategy is to quickly start the flashing right after b-parasite is powered up, before it goes to sleep. Getting this right is tricky, so there is a little dirty hack to make things easier.

The `make flash-loop` command will repeatedly try to flash the firmware. It calls `make flash` in a loop, until it succeeds. If we reset the board while these attempts are happening, things will work out. 

Here's my usual workflow:

```bash
$ make flash_loop
# At this point, there's gonna be a lot of output in the terminal. That's normal.
# On the b-parasite board, briefly connect and disconnect the RST pad to GND. This will
# cause the b-parasite to RST, and the flash-loop command will catch it before it goes
# to sleep.
```

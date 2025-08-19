There are a number of related projects, worth studying for inspiration, and likely a few more not listed here.

## PicoDVI

[PicoDVI](https://github.com/Wren6991/PicoDVI) is the project that started all this. It uses PIO to drive DVI out, rather than HSTX as in the RP2350, therefore requires TMDS encoding in software.

## dvi_out_hstx_encoder

[dvi_out_hstx_encoder](https://github.com/raspberrypi/pico-examples/tree/master/hstx/dvi_out_hstx_encoder) is a good basic intro to DVI output using HSTX, and shows how it's possible to get a DVI signal without much code.

The interrupt scheme is two interrupts per (active) line, one for sync and one for the video. This is done primarily to enable the use of a frame buffer, as the video lines are contiguous. The interrupt timing is sketchy, see [forum thread](https://forums.raspberrypi.com/viewtopic.php?t=387507) for details.

## rp2350pc

See [rp2350pc](https://github.com/paulscottrobson/rp2350pc) for an ambitious support stack designed for the Olimex board.

## Adafruit-DVI-HSTX

[Adafruit-DVI-HSTX](https://github.com/adafruit/Adafruit-DVI-HSTX) is a library packaged for Arduino that drives HSTX in a variety of modes including text and framebuffer. There is some rendering to line buffers in the DMA handler, including pixel doubling (in software) and palette lookup. These are all implemented in C++.

It should not be necessary to do pixel doubling in software, as it can be done using a combination of configuring DMA for 8 or 16 bit transfers, and using the `ENC_N_SHIFTS` feature in HSTX setup. See [forum thread](https://forums.raspberrypi.com/viewtopic.php?t=389414) for more details, and also refer to rp2350pc code, which does this efficiently.

## CircuitPython

[CircuitPython](https://github.com/adafruit/circuitpython) is a beginner-friendly Python variant with support for DVI and many other peripherals. See [Framebuffer_RP2350.c](https://github.com/adafruit/circuitpython/blob/3512e668913437482dba78c23a920fc76b96457a/ports/raspberrypi/common-hal/picodvi/Framebuffer_RP2350.c) in particular for the framebuffer-based DVI implementation.

## Emulators

There is a significant amount of effort on emulators running on Pico hardware.

### reload emulator

The [reload emulator](https://github.com/vsladkov/reload-emulator) for Apple II and related 6502-based computers has RP2040 support and is in the process of also adding RP2350.

### MCUME

The [MCUME](https://github.com/Jean-MarcHarvengt/MCUME) project aggregates quite a number of emulators. The [Adafruit fork](https://learn.adafruit.com/mcume-emulators-on-fruit-jam) has Game Boy and C64 running on a Fruit Jam board, and it's likely more will be coming.

### pico-286

The [pico-286](https://github.com/xrip/pico-286) emulator emulates 286 real mode, and runs on the [MURMULATOR dev board](https://murmulator.ru/).

### Frank Hoedemakers

[Frank Hoedemakers](https://github.com/fhoedemakers) has been actively working on a number of ports. The most mature is [pico-infonesPlus](https://github.com/fhoedemakers/pico-infonesPlus), which is a refined version of InfoNES. This port supports HDMI audio through data islands, but the HDMI support is by PIO rather than HSTX.

In addition, there are at least two more experimental ones: [pico-smsplus](https://github.com/fhoedemakers/pico-smsplus) and 
[pico-genesisPlus](https://github.com/fhoedemakers/pico-genesisPlus).

### pico-mac

Adafruit has forked [pico-mac](https://github.com/adafruit/pico-mac) to run on Fruit Jam.

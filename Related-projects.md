There are a number of related projects, worth studying for inspiration, and likely a few more not listed here.

## PicoDVI

[PicoDVI](https://github.com/Wren6991/PicoDVI) is the project that started all this. It uses PIO to drive DVI out, rather than HSTX as in the RP2350, therefore requires TMDS encoding in software.

## dvi_out_hstx_encoder

[dvi_out_hstx_encoder](https://github.com/raspberrypi/pico-examples/tree/master/hstx/dvi_out_hstx_encoder) is a good basic intro to DVI output using HSTX, and shows how it's possible to get a DVI signal without much code.

The interrupt scheme is two interrupts per (active) line, one for sync and one for the video. This is done primarily to enable the use of a frame buffer, as the video lines are contiguous. The interrupt timing is sketchy, see [forum thread](https://forums.raspberrypi.com/viewtopic.php?t=387507) for details.

## rp2350pc

See [rp2350pc](https://github.com/paulscottrobson/rp2350pc) for an ambitious support stack designed for the Olimex board.

## InfoNES

There are a number of versions of InfoNES for Pico, of which [pico-infonesPlus](https://github.com/fhoedemakers/pico-infonesPlus) is the most feature-packed. This codebase is especially notable for its support of HDMI audio through data islands. However, the codebase seems to be PIO-based rather than HSTX.

## CircuitPython

[CircuitPython](https://github.com/adafruit/circuitpython) is a beginner-friendly Python variant with support for DVI and many other peripherals. See [Framebuffer_RP2350.c](https://github.com/adafruit/circuitpython/blob/3512e668913437482dba78c23a920fc76b96457a/ports/raspberrypi/common-hal/picodvi/Framebuffer_RP2350.c) in particular for the framebuffer-based DVI implementation.

## reload emulator

The [reload emulator](https://github.com/vsladkov/reload-emulator) for Apple II and related 6502-based computers has RP2040 support and is in the process of also adding RP2350.


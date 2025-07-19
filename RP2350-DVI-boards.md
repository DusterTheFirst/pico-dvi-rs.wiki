There are a number of boards which should be able to run this project, and likely more in the pipeline. Ones with DVI pinouts listed have been confirmed to work.

## Adafruit Feather RP2350

The Adafruit [Feather RP2350 with HSTX port](https://www.adafruit.com/product/6000) is one of the earliest and smallest boards that can do DVI out. It does require an additional [adapter](https://www.adafruit.com/product/6055) for HDMI, as well as a 22-pin ribbon cable.

Additional peripherals:
* 8MB PSRAM (optional, not in stock at time of writing)
* NeoPixel

DVI pinout: [2, clock, 1, 0]

See also the [Metro](https://www.adafruit.com/product/6003) which seems to be a variation (with micro SD)

## Adafruit Fruit Jam

The Adafruit [Fruit Jam](https://www.adafruit.com/product/6200) looks like one of the more promising boards, in a credit card form factor and lots of peripherals.

Additional peripherals:
* 8MB PSRAM
* USB hub w/ 2x USB-A
* [TLV320DAC3100](https://www.digikey.com/en/products/detail/texas-instruments/tlv320dac3100irhbt/2353656) stereo DAC
* 5x NeoPixel
* MicroSD
* ESP32-C6 Wi-Fi

## Olimex RP2350pc

The [Olimex RP2350pc](https://www.olimex.com/Products/RaspberryPi/PICO/RP2350pc/open-source-hardware) is another good board. It's an update of a similar 2040 board, designed to run the [reload emulator](https://github.com/vsladkov/reload-emulator).

Additional peripherals:
* Audio in/out
* USB hub w/ 4x USB-A
* MicroSD

DVI pinout: [0, clock, 2, 1]

## Lilygo T-Pico2350

The Lilygo [T-Pico2350](https://lilygo.cc/products/t-pico?srsltid=AfmBOopmCRqxPBCDzT9ULVdlMXh3Cl4BKookikRpuUXzvT6uoMtemFst) is a board including a separate display and enclosure, but skimping on USB connectivity.

Additional peripherals:
* ESP32-C6 Wi-Fi
* 2.33 inch ST7796 LCD w/ capacitive touch
* temperature sensor
* MicroSD

DVI pinout: [clock, 0, 1, 2] inverted

Note: DVI connector is mini-HDMI.

## Waveshare RP2350-PiZero

The Waveshare [RP2350-PiZero](https://www.waveshare.com/wiki/RP2350-PiZero) is a tiny and very inexpensive board that may be able to run this project, though see below regarding DVI pinout. It seems to be optimized to run MicroPython.

Additional peripherals:
* Additional USB-C connector
* MicroSD
* Pads for PSRAM (chip and soldering needed)

DVI pinout: my analysis of the [schematic](https://files.waveshare.com/wiki/RP2350-PiZero/RP2350-PiZero.pdf) suggests that the DVI port is connected to GPIO 32-39, which can be driven by PIO (as in the RP2040) but not HSTX (which is GPIO 12-19). If so, this is a botched design. 

Note: DVI connector is mini-HDMI.


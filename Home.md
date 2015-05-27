### New devices to support
1. [iCEstick](https://github.com/matthiasbock/Hardware/tree/gh-pages/Technologies%20and%20components/Programmable%20logic/Lattice%20HX1K-STICK-ENV%20iCEstick)
2. [iCE40 HX8K breakout board](https://github.com/matthiasbock/Hardware/tree/gh-pages/Technologies%20and%20components/Programmable%20logic/Lattice%20HX8K-B-ENV%20breakout%20board)

Both have a [Micron N25Q032A13ESC40F](http://www.micron.com/~/media/documents/products/data-sheet/nor-flash/serial-nor/n25q/n25q_32mb_3v_65nm.pdf) serial flash chip onboard.

### Functions to support
* read from onboard serial flash memory
* write to onboard serial flash memory
* write to FPGA's SRAM
* (write to FPGA's one-time-writeable PROM)

### FTDI
SPI is an MPSSE mode
 * http://www.ftdichip.com/Support/Documents/AppNotes/AN_135_MPSSE_Basics.pdf

cs_bits = 0x90, pindir = 0x93

Which lines need to go low to access the flash:
That's flash's on CS and FPGA's RESET.
ADBUS4, ADBUS7, that makes for 0x90;
SCK and MOSI need to be outputs, hence 0x03.
Combined, 0x93 for pindir, and 0x90 for CS.
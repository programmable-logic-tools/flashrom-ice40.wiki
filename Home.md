# New devices to support
* iCEstick
* iCE40 HX8K breakout board

# Functions to support
* flash to SRAM
* flash to external PROM/NAND
* flash to internal NAND (if present)

# FTDI
SPI is an MPSSE mode
 * http://www.ftdichip.com/Support/Documents/AppNotes/AN_135_MPSSE_Basics.pdf

cs_bits = 0x90, pindir = 0x93

Which lines need to go low to access the flash:
That's flash's on CS and FPGA's RESET.
ADBUS4, ADBUS7, that makes for 0x90;
SCK and MOSI need to be outputs, hence 0x03.
Combined, 0x93 for pindir, and 0x90 for CS.
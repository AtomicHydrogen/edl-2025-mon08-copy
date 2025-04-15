Containts all VHDL files necessary to generate the bistream for the CMOD A7.

To regenerate the bitstream, take the following steps:
1. Create a Vivado Project (tested on 2022.1) with the Board as CMOD A7 - 15T or CMOD A7 - 35T based on device type
2. Add all the VHDL files as design sources and the XDC file as a constraint.
3. Add a Clocking Wizard IP from the IP Catalog. Configure its input clock as 12 MHz and clk_out_1 as 120MHz.
4. Run Generate Bitstream.

### Overall working of the HDL:  
The Main readout hardware is interfaced with via SPI. In this way, commands are sent and data is received.
A Frame consists of 64 Packets, one from each pixel. We have 16 I2C Masters that are controlled by 16 Bus Schedulers. 
These Bus Schedulers are given commands by the Scheduling Core and return the output data and acknowledgements. 
The output data is stored in a 64 Packet deep FIFO for SPI readout.

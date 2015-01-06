> [Wiki](Home) ▸ **How To Build**

### Directory Structure

    /cores/              -- Cores library, with Verilog sources, test benches and documentation.
    /cores/coregen       -- libraries for Xilinx
    /cores/ipexpress     -- libraries for Lattice
    /boards/             -- Difrrent boards supported
    /boards/ecp3versa    -- Lattice ECP3 Versa Development Kit
    /doc/                -- Documentation.
    /software/monitor    -- Web frontend using node.js
    /software/driver     -- Linux driver

### Building tools

* Lattice ECP3 Verse
  * [Lattice Diamond](http://www.latticesemi.com/products/designsoftware/diamond/downloads.cfm)
* Verilog-HDL simulation
  * [Icarus Verilog](http://www.icarus.com/eda/verilog/) -- `brew install icarus-verilog` on mac
  * [GPL Cver](http://www.pragmatic-c.com/gpl-cver/) -- `brew install gplcver` on mac
* Wave viewer
  * [GTKWave](http://gtkwave.sourceforge.net/) -- `brew install gtkwave` on mac

### Simulation 

NetFPGA-1G

    $ cd boards/netfpga/test/
    $ make
    $ gtkwave test.vcd

### Build

LatticeECP3

    $ cd boards/ecp3versa/synthesis
    $ make

### FPGA configuration

LatticeECP3

    # connect USB cables
    $ cd boards/ecp3versa/synthesis
    $ make load

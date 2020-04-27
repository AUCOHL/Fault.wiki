# Home

Fault is a complete open source design for testing (DFT) solution. It includes automatic test pattern generation (ATPG), scan stitching, static test vector compaction, and JTAG insertion. Fault generates test vectors pseudo-randomly and performs fault simulations using the stuck-at-fault model. 

Fault is composed of seven main options:

### 1. Synth

Synth is a [Yosys-based](http://www.clifford.at/yosys/) synthesis script that synthesizes and maps Verilog RTL into a flatten netlist using a standard cell library. Since Fault is compatible with any flatten netlist, this option could be skipped if the user wants to run their own synthesis script. 

### 2. Cut

Cut removes the flip flops from the flatten netlist and converts it into a pure combinational design.

### 3. Bench

Bench converts a flatten netlist to the ISCAS bench format by mapping the netlist cells to primitive gates. 
This option is needed only, if atalanta is set as the test vector generator in the Main option. 

### 4. PGen

PGen is the main event. It runs fault simulations for a generated test vector set using the stuck-at fault model. The test vector set could be supplied to the simulator externally or it could be internally generated using a pseudo-random number generator or by using [atalanta](https://github.com/hsluoyz/Atalanta). Fault supports two random number generators Swift system default generator and a linear feedback shift register (LFSR).
 
### 5. Compact

Compact performs static test vector compaction on the generated test vector set. 

### 6. Chain

Chain performs scan-chain stitching. Using [Pyverilog](https://github.com/PyHDI/Pyverilog), a boundary scan chain is constructed through a netlist's input and output ports. An internal register chain is also constructed through the netlist's D-flip-flops.

### 7. Tap

Tap adds the [JTAG interface](https://opencores.org/websvn/listing?repname=adv_debug_sys&path=%2Fadv_debug_sys%2Ftrunk%2FHardware%2Fjtag%2Ftap%2Fdoc%2F#path_adv_debug_sys_trunk_Hardware_jtag_tap_doc_) to a chained netlist. This is accomplished by adding its five namesake test access ports: serial test data in (TDI), test mode select (TMS) which navigates an internal finite state machine, serial test data out (TDO), test clock (TCK), and an active low test reset signal (TRST).The interface has been extended to support a custom instruction (ScanIn) to select the internal register scan chain.

## Design Flow

* Firstly, the Verilog RTL is  synthesized into a flattened netlist using _**synth**_. Then, the design is converted into pure combinational design using **_cut_** by cutting out the netlist's internal flip flops and replacing them by input and output ports. 
* This modified netlist is used for the ATPG process done by **_PGen_** which outputs the final coverage and the generated test patterns in a JSON format. If atalanta is set as the test vector generator, the comb-only netlist is first converted to the bench format using **_bench_**. 
* The generated test pattern set is then compacted by _**compact**_ which reduces the number of the generated test vectors without affecting the coverage. Finally, scan chain insertion is done by _**chain**_ and the JTAG interface is added to the inserted scan chains by **_tap_**.

<div align="center">
<img src="https://user-images.githubusercontent.com/25064257/80355567-8a8a6480-8878-11ea-9534-cd6a49a21812.jpg">
</div>

## Tutorial

For a walk-through tutorial on how to use Fault, check the sidebar.

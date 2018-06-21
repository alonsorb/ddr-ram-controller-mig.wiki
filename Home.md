Projects that process large amounts of data, or that require to implement off-line processing often make use of external memory to satisfy their computing needs. For those designs modern FPGA boards often include DDR SDRAM to provide external volatile storage, whose capacity greatly exceeds those of internal memory blocks.

This repository presents a memory controller to be used alongside Xilinx Memory Interface Generator (MIG) to abstract the complexity of the memory interface and speed up project integration.

An easy to use AXI protocol implementation is already provided by Xilinx's MIG. However as external memory is usually the bottleneck on high performance systems, the overhead added by the use of the AXI protocol might not be acceptable, thus a pure HDL implementation might be a good option to increase performance.

### Sections

* [MIG](https://github.com/alonsorb/ddr-ram-controller-mig/wiki/MIG)
* [Controller](https://github.com/alonsorb/ddr-ram-controller-mig/wiki/Controller)
* [Usage](https://github.com/alonsorb/ddr-ram-controller-mig/wiki/Usage)
* [Performance](https://github.com/alonsorb/ddr-ram-controller-mig/wiki/Performance)

### Overview

#### User Interface Signals

<p align="center">
<img src="https://github.com/alonsorb/ddr-ram-controller-mig/blob/master/img/diagram-user.svg">
</p>

#### DDR SDRAM Physical Signals

<p align="center">
./images/MIG-Genesys-2-7.png
<img src="https://github.com/alonsorb/ddr-ram-controller-mig/blob/master/img/diagram-ram.svg">
</p>

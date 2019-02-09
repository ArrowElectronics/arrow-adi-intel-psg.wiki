# Table of Contents
1. [Critical Link MitySOM-A10S Development Kit](#critical-link-mitysom-a10s-development-kit)
2. [Critical Link MitySOM-A10S System On Module](#critical-link-mitysom-a10s-system-on-module)
3. [Analog Devices ADRV9371-WPCBZ Development Board](#analog-devices-adrv9371-wideband-pcbz-development-board)


Notes      - talk to the above block diagram
      - provide links to an appendix (packages of bom , schematics etc)
      - links to datasheets etc



## [Critical Link MitySOM-A10S Development Kit](https://www.criticallink.com/product/mitysom-a10s-development-kit/)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10S_DK_n.png" width="700" />

The major components of the Critical Link MitySOM-A10S Development Kit are identified by numbers:

1. MitySOM-A10S
2. Ethernet RJ-45 interface
3. USB-OTG interface
4. USB-serial interface
5. FMC loopback interfaces supporting gigabit transceivers, LVDS and single-ended I/Os
6. PCIe x8 edge connector (optional)
7. Power management


## [Critical Link MitySOM-A10S System On Module](https://www.CriticalLink.com/product/mitysom-a10s/)

The Critical Link MitySOM-A10S system on a module featuring the Intel Arria10 SoC  (system on a chip) with dual core Arm Cortex A9 32-bit RISC processors is a highly-configurable, medium-form-factor module.  In addition to the processor, the module includes on-board power supplies, two DDR4 RAM memory subsystems, optional eMMC, micro SD card, a fan controller, RTC, a USB 2.0 on the go (OTG) port, and a temperature sensor. The MitySOM-A10S provides a complete and flexible CPU infrastructure for highly integrated embedded systems.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10S_SOM_n.PNG" width="500" />

The major components of the Critical Link MitySOM-A10S are identified by numbers:

1. Intel Arria 10 
    - SX Processor:
      -	Dual ARM Cortex A9 MPU
      -	Up to 1500 MHz max clock speed
      -	Dual NEON SIMD Coprocessors
      -	32KB L1 Program Cache (per core)
      -	32KB L1 Data Cache (per core)
      -	512 KB L2 Cache (shared)
      -	Up to 138 User FPGA I/O pins
      -	Up to 4 additional HPS Only Pins
      -	Twelve 8 Gbps Transceiver Pairs
    - FPGA Fabric:
      - Up to 480K Logic Elements (LE)
      - 460MHx Global Clock
      - Up to 28Mb M20K Memory
      - Up to 4.3Mb MLAB Memory
      - Up To 1368 Floating Point Multipliers 
      - Up To 2736 Fixed Point Multipliers 
      - 32 Global Clock Networks 
      - Twelve 8 Gbps Transceivers 
      - 1 x8 PCIe Hard IP Block (Up to Gen 3) 
      - 1 x4 Bonded Set 

2. Bank 1: Up to 4 GB DDR4 
      - 32 bits wide
      - 8.5 GBps burst transfer rate shared with HPS

3. Bank 2: Up to 2 GB DDR4
      - 16 bits wide
      - 4.24 GBps burst transfer rate

4. JTAG connector on-module

5. On board MicroSD Card Interface (bottom side)

6. Optional eMMC

7. Hirose 144-pin Board-to-Board Connector

8. FMC (HPC) Board-to-Board Connector

* Integrated Power Management
* On Board USB 2.0 PHY
* On Board RTC
* 2 On Board Temperature Sensors
* Power, Reset and Clock Management



Figure 24: MitySOM-A10S Board Functional Block Diagram







The MitySOM Devkit with the MitySOM-A10s attached to it is shown in Figure 7 below, with components identified.



 

Figure 25: MitySOM Devkit with  MitySOM-A10S attached





Figure 8 depicts a detailed view of the Critical Link MitySOM-A10S development kit and IP blocks implemented in the FPGA.
 
Figure 26: Critical Link MitySOM-A10S Dev Kit Block Diagram

## Analog Devices ADRV9371-Wideband PCBZ Development Board
The ADRV9371-W/PRBZ FMC radio card (Figure 9) features the AD9371 highly integrated RF Transceiver shown in Figure 9. 

 
Figure 27: Analog Devices ADRV9371-W/PCBZ Development Board Top View

 
Figure 28: Analog Devices AD9371 Highly Integrated RF Transceiver

In figures 11 and 12 below, the top view and the bottom view of the Analog Devices ADRV9371-W/PCBZ Development boar are shown, for identification purposes.

 
Figure 29: Analog Devices ADRV9371-W/PCBZ Development Board Top View

 
Figure 30: Analog Devices ADRV9371-W/PCBZ Development Board Bottom View

Figure 13 is a block diagram of the ADRV9371-W/PCBZ Eval board (Development Board).  In this diagram one can see how the clock is being sourced from the onboard 122.88MHz voltage controller crystal oscillator feeding the AD9528 JESD204B clock generator which provides all of the clocks to both the AD9371 module and the FMC connector, where it will route to the Critical Link MitySOM A10S.  Also shown is the ADP5054 quad buck regulator integrated power solution powered by the FMC connector, the AD7291 8-channel, 12-bit SAR voltage sensor, and the hi-speed RX and Tx links connecting from the AD9371 to the FMC connector.


 

Figure 31: ADRV9371-W/PCBZ Evaluation Board Block Diagram



 


Figure 32: Analog Devices AD-FMCDAQ2-EBZ Evaluation Board Top (Left) and Bottom (Right)
https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-ADRV9371.html
The ADRV9371-W/PCBZ Evaluation Board contains the following.
•	AD9371 with
o	2x Differential Transmit outputs
o	2x Differential Receive Inputs
o	2x Observation Receiver Inputs
o	1x Sniffer Receiver Path Input
o	JESD2048B digital interface
•	AD9528-1 14-Output 1GHz Clock Generator
•	FPGA Mezzanine Card (FMC) High-Speed Connector
Also:
•	ADP5054 Quad Buck Regulator Integrated Power Solution
•	Miscellaneous Timing components
•	Two 8GB SD cards
o	One for Linux driver and IIO Scope (AD-FMC-SDCARD)
o	One for Windows-based GUI (ADRV9371-SDCARD)

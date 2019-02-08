# Table of Contents
1. [Critical Link MitySOM-A10S System On Module](#critical-link-mitysom-a10s-system-on-module)
2. [Analog Devices ADRV9371-WPCBZ Development Board](#analog-devices-adrv9371-wideband-pcbz-development-board)


Notes      - talk to the above block diagram
      - provide links to an appendix (packages of bom , schematics etc)
      - links to datasheets etc


## Critical Link MitySOM-A10S System On Module

The highly-configurable, medium-form-factor Critical Link MitySOM-A10S system on a module featuring the Intel Arria10 SoC  (system on a chip) with dual core Arm Cortex A9 32-bit RISC processors is shown in the figure (5) below.  In addition to the processor, the module includes on-board power supplies, two DDR4 RAM memory subsystems, optional eMMC, micro SD card, a fan controller, RTC, a USB 2.0 on the go (OTG) port, and a temperature sensor. The MitySOM-A10S provides a complete and flexible CPU infrastructure for highly integrated embedded systems.

 https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10S_SOM_n.PNG

Figure 22: MitySOM-A10S, Critical Link Arria 10 SX FPGA System On Module



The major components of the Critical Link MitySOM-A10s are identified in Figure 5.



 
Figure 23: MitySOM-A10S, Critical Link SOM Parts identification, Top


•	https://www.CriticalLink.com/product/mitysom-a10s/ 

User guide: https://www.altera.com/content/dam/altera-www/global/en_US/support/boards-kits/arria10/FPGA/A10-FPGA-ES3-DK-UG_1.pdf


The Critical Link MitySOM-A10S  includes the following hardware:
•	Intel Arria 10 SX Processor:
o	Dual ARM Cortex A9 MPU
o	Up to 1500 MHz max clock speed
o	Dual NEON SIMD Coprocessors
o	32KB L1 Program Cache (per core)
o	32KB L1 Data Cache (per core)
o	512 KB L2 Cache (shared)
o	Up to 138 User FPGA I/O pins
o	Up to 4 additional HPS Only Pins
o	Twelve 8 Gbps Transceiver Pairs

•	Memory Interfaces
o	Bank 1: Up to 4 GB DDR4
	32 bits wide
	8.5 GBps burst transfer rate
	Shared with HPS
o	Bank 2: Up to 2 GB DDR4
	16 bits wide
	4.24 GBps burst transfer rate
o	Integrated Power Management
o	JTAG connector on-module
o	On Board USB 2.0 PHY
o	On board MicroSD Card Interface
o	Optional eMMC
o	On Board RTC
o	2 On Board Temperature Sensors
o	Power, Reset and Clock Management

•	FPGA Fabric
o	Up to 480K Logic Elements (LE)
o	460MHx Global Clock
o	Up to 28Mb M20K Memory
o	Up to 4.3Mb MLAB Memory
o	Up To 1368 Floating Point Multipliers 
o	Up To 2736 Fixed Point Multipliers 
o	32 Global Clock Networks 



•	Serial Transceivers
o	Twelve 8 Gbps Transceivers 
o	1 x8 PCIe Hard IP Block (Up to Gen 3) 
o	1 x4 Bonded Set 
•	2 GB DDR4 FPGA SDRAM, 4GB DDR4 HPS SDRAM
•	Two FMC loopback interfaces supporting gigabit transceivers, LVDS and single-ended I/Os
•	One quad small-form-factor pluggable (QSFP) and one SFP+ port
•	PCIe x8 edge connector
•	Serial digital interface (SDI) channel
•	AC adapter power cables
•	Ethernet and USB cables


A functional block diagram of the Critical Link MitySOM-A10S board is shown below in Figure 6.



 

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

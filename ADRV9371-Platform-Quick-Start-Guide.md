# Table of Contents
1. [Introduction](#introduction)
2. [Install Required Hardware](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Hardware-(ADRV9371))
3. [Prepare and Install the SD Card](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(ADRV9371))
4. [Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(ADRV9371))
5. [Run the Demonstration](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Run-the-Demonstration-(ADRV9371))

## Introduction

The ADRV9371 Platform is a complete development platform for applications that require high-performance radios over a wideband frequency range. It connects an Intel PSG Arria 10 SoC FPGA to an ADRV9371 evaluation board by using the space-saving high-speed JESD204B serial interface.  

This Quick Start Guide describes the hardware and software setup needed to run the Example Design.

In addition this Guide instructs the user how to use the example design to verify interoperability between the FPGA and the AD9371. This is done by using the IIO Oscilloscope application to generate outbound DAC waveforms that are looped back to the ADC and displayed in time or frequency domains.
 
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/mitysom_adrv9371_block_diagram.PNG" width="1000" />








[CAT-6A 1000BASE-T GigE Ethernet Cable]: <https://www.arrow.com/en/products/mp-6arj45snng-005/amphenol>

Pasted from the word doc (edit later) .............
The Arrow High-Speed Radio Card Development Board is a complete development platform for applications that require high-performance radios over a wideband frequency range,  with the space-saving high-speed GSPS JESD204B serial interface. 
Featuring Analog Devices’ AD9371, a highly integrated wideband RF transceiver with integrated synthesizers and DSP functions, and the Intel Arria 10 SoC FPGA on the Critical Link MitySOM-A10S , the kit allows them to communicate across 4 serial lanes in each direction at speeds of up to 6.144Gbps per lane.  Also provided are all the timing and power components required to both develop solutions and demonstrate the capabilities of JESD204B.  
With lane rates up to 6.144Gbps this is the ideal platform for developing a wide range of applications including:
o	3G/4G micro and macro base stations
o	3G/4G multicarrier picocells
o	FDD and TDD antenna systems
o	Microwave NLOS backhaul systems
o	Test and measurement applications
o	Software defined radios (SDR) 


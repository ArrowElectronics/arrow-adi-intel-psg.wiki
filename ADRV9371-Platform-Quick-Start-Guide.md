# Table of Contents
1. [Introduction](#introduction)
2. [Install Required Hardware](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Hardware-(ADRV9371))
3. [Prepare and Install the SD Card](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(ADRV9371))
4. [Install Required Software](#install-required-software)
5. [Run the Demonstration](#run-the-demonstration)

## Introduction

The ADRV9371 Platform is a complete development platform for applications that require high-performance radios over a wideband frequency range. It connects an Intel PSG Arria 10 SoC FPGA to an ADRV9371 evaluation board by using the space-saving high-speed JESD204B serial interface.  

This Quick Start Guide describes the hardware and software setup needed to run the Example Design.

In addition this Guide instructs the user how to use the example design to verify interoperability between the FPGA and the AD9371. This is done by using the IIO Oscilloscope application to generate outbound DAC waveforms that are looped back to the ADC and displayed in time or frequency domains.
 




## Install Required Software
There are a few software components which need to be installed in order to run this demo successfully:

1. [Virtual Machine](#virtual-machine)
2. [Network IP Scanner](#network-ip-scanner)
3. [IIO Oscilloscope](#iio-oscilloscope)



### Virtual Machine
If running this demo on a Microsoft Windows machine, a Virtual Machine (VM) running a Linux OS is required.
The VM needs to run inside of a 

#### Getting a VM
1. Download a [VMware Workstation Player](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
2. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/Ubuntu+64-bit.7z) VM and unzip it.
3. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.
4. Click \"*Play virtual machine". You will be asked about copying or moving it, select \"*I Copied it*\"
You should see the Ubuntu 64-bit VM in the image below:
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" />


### Network IP Scanner

The IP address of the Arria 10 dev board on your network needs to be determined using a Network IP Scanner tool.

* Acquire and install [Angry IP Scanner](https://angryip.org/).

### IIO Oscilloscope
This step is performed inside of the Virtual Machine.

IIO Oscilloscope is a tool developed by Analog Devices. It can be downloaded for windows or Linux from this web site: 
https://wiki.analog.com/resources/tools-software/linux-software/iio_oscilloscope 

## Run the Demonstration

### Determine the Platforms Network IP address
* Run the Network Scanner

                 (Image Place Holder)


### Open the VM and Launch IIO Oscilloscope

### Create Plots

[ADRV9371-W/PCBZ]: <https://www.arrow.com/en/products/adrv9371-wpcbz/analog-devices>
[MitySOM-A10S development kit]: <https://www.arrow.com/en/products/80-001201/critical-link>
[RG316 SMA RF Cables]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>
[CAT-6A 1000BASE-T GigE Ethernet Cable]: <https://www.arrow.com/en/products/mp-6arj45snng-005/amphenol>



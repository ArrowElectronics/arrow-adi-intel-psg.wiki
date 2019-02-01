# Table of Contents
1. [Introduction](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/adrv9371-quick-start-guide-install-required-hardware)
2. [Install Required Hardware](#install-required-hardware)
3. [Prepare and Install the SD Card](#prepare-and-install-the-sd-card)
4. [Install Required Software](#install-required-software)
5. [Run the Demonstration](#run-the-demonstration)

## Introduction

The ADRV9371 Platform is a complete development platform for applications that require high-performance radios over a wideband frequency range. It connects an Intel PSG Arria 10 SoC FPGA to an ADRV9371 evaluation board by using the space-saving high-speed JESD204B serial interface.  

This Quick Start Guide describes the hardware and software setup needed to run the Example Design.

In addition this Guide instructs the user how to use the example design to verify interoperability between the FPGA and the AD9371. This is done by using the IIO Oscilloscope application to generate outbound DAC waveforms that are looped back to the ADC and displayed in time or frequency domains.
 

## Install Required Hardware
The ADRV9371 Platform is comprised of three (3) components:
* Analog Devices [ADRV9371-W/PCBZ] data converter board
* Critical Link [MitySOM-A10S development kit] p/n: 80-001201 (includes MitySOM-A10S SOM p/n: 80-001124, Ethernet cable, and AC/DC 12V@5A Power Supply)
* (2) 9" [RG316 SMA RF Cables]

### Assemble the Hardware
* Assemble the 3 boards as shown in the image below:
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10SoC-ADRV9371.png" width="800" />

* Connect an RF Cables for loopback operation between J305 and J200 for the TX1/RX1 and between J306 and J201 for the TX2/RX2 channel as shown in Fig below:

                  (Image Place Holder)

* Connect the Ethernet cable between the PC and J400 of the Critical Link Carrier board.

                 (Image Place Holder)


* Connect the 12VDC power source to P700 of the Critical Link Carrier board.

                 (Image Place Holder)



## Prepare and Install the SD Card

This can be done with a Linux or Windows host. Both sets of instructions are listed below.

### Copy the bootable image to the SD card using a Linux host
1. Download the SD card image archive.
```sh
placeholder link goes here
```
2. Extract the SD card image from the binaries archive.
```sh
$ tar -xzf placeholder.img.tar.gz
```
3. Determine the device associated with the SD card on the host.
```sh
$ cat /proc/partitions before and after inserting the card in the reader. eg. /dev/sdx/
```
4. Use dd utility to write the SD image to the SD card. Use soceds1 as the password when prompted.
```sh 
$ sudo dd if=placeholder.img of=/dev/sdx bs=512
```
5. Use sync utility to flush the changes to the SD card.
```sh 
$ sudo sync
```
### Copy the bootable image to the SD card using a Windows host
1. Download the SD card image archive.
```sh
placeholder link goes here
```
2. Extract the SD card image from the binaries archive using a BASH shell
```sh
$ tar -xzf placeholder.img.tar.gz
```
3. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

5. Select the Image File. Navigate to placeholder.img

6. Press the write button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" />


### Boot the system

Place the SD card in the blah blah blah and turn on the Platform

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



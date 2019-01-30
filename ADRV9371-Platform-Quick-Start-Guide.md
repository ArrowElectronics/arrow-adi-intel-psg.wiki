## Hardware Needed
The Arrow High Speed Data Acquisition Development kit is comprised of three (3) components:
* Analog Devices [ADRV9371-W/PCBZ] data converter board
* Critical Link [MitySOM-A10S development kit] p/n: 80-001201 (includes MitySOM-A10S SOM p/n: 80-001124, Ethernet cable, and AC/DC 12V@5A Power Supply)
* (2) 9" [RG316 SMA RF Cables]

## Software Needed
There are a few software components which need to be installed in order to run this demo successfully:

1. [Virtual Machine](#virtual-machine)
2. [Network IP Scanner](#network-ip-scanner)
3. [IIO Oscilloscope](#iio-oscilloscope)

## Assembling the kit
* Assemble the 3 boards as shown in the image below:
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10SoC-ADRV9371.png" width="800" />

* Connect an RF Cables for loopback operation between J305 and J200 for the TX1/RX1 and between J306 and J201 for the TX2/RX2 channel as shown in Fig below:

                  (Image Place Holder)

* Connect the Ethernet cable between the PC and J400 of the Critical Link Carrier board.

                 (Image Place Holder)


* Connect the 12VDC power source to P700 of the Critical Link Carrier board.

                 (Image Place Holder)



## Obtaining the SD Card image

## Virtual Machine
If running this demo on a Microsoft Windows machine, a Virtual Machine (VM) running a Linux OS is required.
The VM needs to run inside of a 

### Getting a VM
1. Download a [VMware Workstation Player](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
2. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/Ubuntu+64-bit.7z) VM and unzip it.
3. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.
4. Click \"*Play virtual machine". You will be asked about copying or moving it, select \"*I Copied it*\"
You should see the Ubuntu 64-bit VM in the image below:
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" />


## Network IP Scanner

The IP address of the Arria 10 dev board on your network needs to be determined using a Network IP Scanner tool.

This step is performed inside of the Virtual Machine.

### Install Network Scanner 

* In a Linux terminal window, execute the command \"*sudo apt-get install gdebi*\" to install \"*gdebi*\" needed for installing \"*Angrey IP Scanner*\".  The password is **soceds1**
* At the linux propmpt, enter \"*wget http://github.com/angryip/ipscan/releases/download/3.5.5/ipscan_3.5.5_amd64.deb*\" to download the IP Scanner
* At the linux prompt, enter \"*sudo gdebi ipscan_3.5.5_amd64.deb*\",and enter password when asked, to install the IP scanner.

### Running the Network Scanner 

                 (Image Place Holder)

## IIO Oscilloscope
This step is performed inside of the Virtual Machine.

IIO Oscilloscope is a tool developed by Analog Devices. It can be downloaded for windows or Linux from this web site: 
https://wiki.analog.com/resources/tools-software/linux-software/iio_oscilloscope 

## open the vm and iio oscilloscope

## play

[ADRV9371-W/PCBZ]: <https://www.arrow.com/en/products/adrv9371-wpcbz/analog-devices>
[MitySOM-A10S development kit]: <https://www.arrow.com/en/products/80-001201/critical-link>
[RG316 SMA RF Cables]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>
[CAT-6A 1000BASE-T GigE Ethernet Cable]: <https://www.arrow.com/en/products/mp-6arj45snng-005/amphenol>
[Angry IP Scanner]: <https://github.com/angryip/ipscan/releases>


## Hardware Needed
The Arrow High Speed Data Acquisition Development kit is comprised of six (6) components:
* Analog Devices [ADRV9371-W/PCBZ] data converter board
* Critical Link [MitySOM-A10S SOM] p/n: 80-001124
* Critical Link [MitySOM-A10S development kit] p/n: 80-001201 (includes Ethernet cable and AC/DC 12V@5A Power Supply)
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
The VM needs to run inside of a [VirtualBox](https://www.virtualbox.org/wiki/Downloads) which needs to be downloaded and installed (with default settings).

Critical Link offers a VM on their support website, with installation instructions:
[MitySOM-A10S Development Virtual Machine](https://support.criticallink.com/redmine/projects/mitysom_a10s/wiki/Development_VM)

**\[Note\]\:** Make sure you install the VirtualBox version called out in the Critical Link instructions.


## Network IP Scanner
This step is performed inside of the Virtual Machine.

Using a utility like [Angry IP Scanner] or similar determine the IP address of the Arria 10 dev board on your network. The Hostname should appear like this; 

                 (Image Place Holder)

## IIO Oscilloscope
This step is performed inside of the Virtual Machine.

IIO Oscilloscope is a tool developed by Analog Devices. It can be downloaded for windows or Linux from this web site: 
https://wiki.analog.com/resources/tools-software/linux-software/iio_oscilloscope 

## open the vm and iio oscilloscope

## play

[ADRV9371-W/PCBZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9371.html>
[MitySOM-A10S SOM]: <https://www.criticallink.com/product/mitysom-a10s/>
[MitySOM-A10S development kit]: <https://www.criticallink.com/product/mitysom-a10s-development-kit/>
[RG316 SMA RF Cables]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>
[CAT-6A 1000BASE-T GigE Ethernet Cable]: <https://www.arrow.com/en/products/mp-6arj45snng-005/amphenol>
[AC to 12VDC@5A]: <https://www.arrow.com/en/products/gst60a12-p1j/mean-well-enterprises>
[Angry IP Scanner]: <https://angryip.org/>


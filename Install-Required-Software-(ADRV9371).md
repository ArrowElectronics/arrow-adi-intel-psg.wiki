## Install Required Software
There are a few software components which need to be installed in order to run this demo successfully:

1. [Virtual Machine](#virtual-machine)
2. [DHCP Server](#dhcp-server)
3. [IIO Oscilloscope](#iio-oscilloscope)



### Virtual Machine
If running this demo on a Microsoft Windows machine, a Virtual Machine (VM) running a Linux OS is required.
The VM needs to run inside of a player like VMware.

#### Getting a VM
1. Download a [VMware Workstation Player](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
2. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/Ubuntu+64-bit.7z) VM and unzip it.
3. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.
4. Click \"*Play virtual machine*\". You will be asked about copying or moving it, select \"*I Copied it*\"
You should see the Ubuntu 64-bit VM in the image below:
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" />


### DHCP Server

The IP address of the Arria 10 dev board is fixed to 192.168.0.2. In order to connect the development kit directly to the PC Ethernet port, a DHCP Server needs to be running on the PC.

* Acquire the [setup.7z](<! -- Still to be deposited -->).
* Unzip the file and enter the "setup" folder it creates.
* Right-click ___JESD204B_Demo.bat___ and "Run as Administrator".


### IIO Oscilloscope

IIO Oscilloscope is a tool developed by Analog Devices. It can be downloaded for windows or Linux from this web site: 
https://wiki.analog.com/resources/tools-software/linux-software/iio_oscilloscope

**NOTE:** IIO Oscilloscope is already pre-installed in the VM. 



[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Quick-Start-Guide)
# Install Required Software
There are a few software components which need to be installed in order to run this demo successfully:

1. [Virtual Machine](#virtual-machine)
2. [DHCP Server](#dhcp-server)
3. [IIO Oscilloscope&trade;](#iio-oscilloscope)



## Virtual Machine
If running this demo on a Microsoft Windows machine, a Virtual Machine (_VM_) running a Linux OS is required.
The VM needs to run inside of a player like _VMware_&reg;.

### Getting a VM
1. Download a [VMware Workstation Player&reg;](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
2. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/Ubuntu+64-bit.7z) VM and unzip it.
3. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.
4. Click \"*Play virtual machine*\". You will be asked about copying or moving it, select \"*I Copied it*\"
You should see the Ubuntu 64-bit VM in the image below:
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" hspace="40"/>


## DHCP Server

The Host computer is connected via ethernet directly to the target board. A DHCP server facility is provided to set up IP addresses for both the host and the target. The host is hard wired to 192.168.0.1 and the target is allocated 192.168.0.2
When using the IIO Oscilloscope&trade; application or any other User Space application designate the target address as 192.168.0.2

* Acquire [dhcp_server.7z](https://s3.amazonaws.com/arrow_sjk/dhcp_server.7z).
* Unzip the file.


## IIO Oscilloscope&trade;

IIO Oscilloscope&trade; is a tool developed by Analog Devices. It can be downloaded for windows or Linux from this web site: 
https://github.com/analogdevicesinc/iio-oscilloscope/releases (Download and install v0.10)


**NOTE:** IIO Oscilloscope&trade; is already pre-installed in the VM. 


__[Next- Run the Demonstration](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Run-the-Demonstration-(ADRV9371))__ <br>
[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Quick-Start-Guide)
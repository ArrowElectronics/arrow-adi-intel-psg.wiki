A Linux host running Ubuntu 16.04 LTS  is required to build the Bootloader, Linux Kernel & Linux Device Tree.
A Virtual Machine (_VM_) is provided to the reader for this purpose. For convenience, the VM also includes the Quartus and SoC EDS development tools. These are used to build the Golden Hardware Reference Design (GHRD).

## Micro SD Card

A Micro SD Card with at least 8GB of capacity is required.

## USB to Micro SD Card Adapter

A USB to Micro SD card adapter is required. [One like this](https://www.amazon.com/Anker-Portable-Reader-RS-MMC-Micro/dp/B006T9B6R2/ref=sr_1_4?crid=23EE0ALWFOPI3&dchild=1&keywords=usb+to+micro+sd+card+reader+adapter&qid=1608830596&sprefix=usb++to+micro+sd+card+reader%2Caps%2C177&sr=8-4) can be used.

## Install the Arrow USB Programmer

The Arrow USB Programmer provides a JTAG path to the Cyclone V SoC device. It supports programming and debug capability for developers. In order to use it with the Intel FPGA tools in the VM, the Windows drivers must be installed.

[Download and install the Arrow USB Programmer Windows Drivers](https://shop.trenz-electronic.de/trenzdownloads/Trenz_Electronic/Software/Drivers/Arrow_USB_Programmer/Arrow_USB_Programmer_2.4/Arrow_USB_Programmer_2.4_win64.zip)

Connect the Arrow USB Programmer to the Virtual Machine. The image below will be visible after the DataStorm DAQ JTAG port is connected to the host computer. 
  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/arrow_blaster.png" width="300" hspace="40"/>

## Install the VM and software  

- A core i5 or i7 machine running Windows is required with at least 50 Gbytes of free disk space. 
- The machine must support Virtualization and be enabled in the BIOS.

### Getting a VM
1. Download a [VMware Workstation Player&reg;](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
1. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/Ubuntu+64-bit+(ADI+50GB).7z) VM and unzip it.
1. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit (ADI 50GB).vmx*\" file and double-click it.

   **Note:** The default VM is configured for 32GB memory and 8 Processors. If your machine has less resources, make adjustments in the **_Edit virtual machine settings_**.

4. Click \"*Play virtual machine*\". You will be asked about copying or moving it, select \"*I Copied it*\"
You should see the Ubuntu 64-bit VM in the image below:
5. The password for this Virtual Machine is *soceds1*
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" hspace="40"/> 

  
---  

__[Next - Build HDL](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-HDL)__

__[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-the-Example-Design)__  
__[Return to ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-User-Guide)__  
Several tool installations are required to build the example. &nbsp;You will need the following:  
- ___Quartus Prime Standard&reg;___ to build the project (this project uses ___version 18.0.0___)  _(see below)_
- A linux virtual machine or 
- A standalone linux host with **_the appropriate gcc toolchain dependencies installed_**

### Install the Intel PSG&reg; development tools  
An installation of ___Quartus Prime Standard&reg;___ is required to build the hw reference design (this project uses ___version 18.0.0___)  
- Download the tools from the [Download Center for FPGAs](http://fpgasoftware.intel.com/18.0/?edition=standard&platform=windows&download_manager=dlm3)  
- Make sure to select ___standard edition___ and ___release 18.0___ in the pulldowns
- Follow the instructions on the page.  
- To obtain a quartus license, visit the [Self-Service Licensing Center](https://www.intel.com/content/www/us/en/programmable/support/support-resources/support-centers/licensing.html).  For a temporary license, select ___Generate Companion or Temporary Licenses___  in the navigation table.  

### Install the VM and software  

## Virtual Machine
A Virtual Machine (_VM_) running a Linux OS, is required when building the kernel, device tree and uboot for the target board. The VM needs to run inside of a player like _VMware_&reg;.

## ___CAUTION : Do not make any symbolic links in the VM to the project on Windows file system.___

### Getting a VM
1. Download a [VMware Workstation Player&reg;](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
2. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/Ubuntu+64-bit.7z) VM and unzip it.
3. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.
4. Click \"*Play virtual machine*\". You will be asked about copying or moving it, select \"*I Copied it*\"
You should see the Ubuntu 64-bit VM in the image below:
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" hspace="40"/> 
  
<br><br>  

__[Next - Build HDL](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-Build-HDL)__

__[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-Build-the-Example-Design)__  
__[Return to AD-FMCDAQ2 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-User-Guide)__  
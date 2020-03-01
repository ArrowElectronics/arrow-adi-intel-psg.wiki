## NOTE: Please observe which version of the iWave&trade; Carrier Card you have by clicking [here](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iWave-DAQ2-Platforms).

# Table of Contents

1. [Build with provided Virtual Machine](#build-with-provided-virtual-machine)
2. [Build with user Linux Host](#build-with-user-linux-host) 

## Build with provided Virtual Machine  
1. Source the environment   

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo  

        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera iwg24d branch  
  
        $ git checkout altera_iwg24d  
  
5. Set the defconfig  

        $ make socfpga_adi_defconfig  
  
6. Build the kernel  
  
        $ make zImage  
  
7. Build the device tree blob

  - do the following to update the files in the working tree for the Legacy 1.1 or 2.0 carrier ... 

        $ make socfpga_arria10_iwg24d_daq2.dtb 

  - or do the following to update the files in the working tree for the Custom 2.0 carrier ...  

        $ make socfpga_arria10_iwg24d_daq2_cc.dtb 

## Build with user Linux Host  
### a - Setting up the tool chain  
  
1. Download the [Linaro toolchain](https://releases.linaro.org/components/toolchain/binaries/latest-5/arm-linux-gnueabi/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz)  
  

2. Create a directory where the toolchain will be extracted  
  
        $ mkdir ~/gcc-linaro  

3. Change into the new directory  

        $ cd ~/gcc-linaro  

4. Extract the toolchain  

        $ tar xzf ~/Downloads/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz  
  
5. Create a simple script in your favorite text editor to setup the build in environment.  
Call it _env.sh_ in _~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi_  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/build_env_script.PNG" width="700" />
  
<br><br>
### b - Building the Kernel and Device Tree  
  

1. Source the environment  

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo  

        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera iwg24d branch  
  
        $ git checkout altera_iwg24d   
  
5. Set the defconfig  

        $ make socfpga_adi_defconfig  
  
6. Build the kernel  
  
        $ make zImage  
  
7. Build the device tree blob  

  - do the following to update the files in the working tree for the Legacy 1.1 or 2.0 carrier ... 

        $ make socfpga_arria10_iwg24d_daq2.dtb 

  - or do the following to update the files in the working tree for the Custom 2.0 carrier ...  

        $ make socfpga_arria10_iwg24d_daq2_cc.dtb 
  
<br><br>

**[Next - Build uboot](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-Build-uboot)**
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-Build-the-Example-Design)**  
**[Return to AD-FMCDAQ2 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-User-Guide)**  

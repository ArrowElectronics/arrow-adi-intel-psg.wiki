# Building a cloned Linux project  
  
#### The linux kernel source is held in the adi github repository.  
  
### Follow these steps to...  
-  [obtain a clone of the ADI Linux repository](#1---clone-the-adi-linux-repository)      
-  [build the FPGA image](#2---build-the-fpga-image)  
-  [build using Intel PSG Processes](#3---build-the-following-using-traditional-intel-psg-processes)  
-  [building the kernel](#4a---building-the-kernel)  
-  [build the kernel and device tree](#4b---kernel-and-device-tree-build-instructions)  
-  [verification process](#6---verification-of-process---rick-matsick)  
  

### 1 - Clone the ADI linux repository

&nbsp;&nbsp;&nbsp;&nbsp;1. open a git shell such as Git BASH  
  

&nbsp;&nbsp;&nbsp;&nbsp;2. navigate to a selected directory  
  

&nbsp;&nbsp;&nbsp;&nbsp;3. git clone [https://github.com/analogdevicesinc/linux.git](#https://github.com/analogdevicesinc/linux.git)  
  

&nbsp;&nbsp;&nbsp;&nbsp;4. cd hdl  
  

&nbsp;&nbsp;&nbsp;&nbsp;5. git checkout altera_4.9 ?? confirm . Does this include source for the a10 soc version of the ad9371 ?? confirm  
  

The linux bootable SD card image for these soc development platforms can be downloaded here https://wiki.analog.com/resources/tools-software/linux-software/embedded_arm_images#download_linux_image

The image contains a common rootfs for all platforms. It also provides specific fpga images, devicetrees, bootloader and kernel images for each specific platform. The rootfs is based on linaro 14.04. adi has added utilities such asiiod daemon, iio oscilloscope etc. to the image. The utilities can be remotely upgraded.

__Below is a snapshot of the folder structure on the SD card__
  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/sd_card_folder_structure.png" width="800" />

### 2 - Build the FPGA image  
  
&nbsp;&nbsp;&nbsp;&nbsp;use the process described in [Build HDL](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Build-HDL)  
  
### 3 - Build the following using traditional Intel PSG processes  
  
&nbsp;&nbsp;&nbsp;&nbsp;a. uboot preloader  
  

&nbsp;&nbsp;&nbsp;&nbsp;b. devicetree. Use the following templates located in ___linux/arch/arm/boot/dts___ in altera_4.9 branch or master ?? confirm  
  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. &nbsp;__socfpga_arria10.dtsi__  
  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. &nbsp;__socfpga_arria10_socdk.dtsi__  
  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. &nbsp;__adi-ad9371.dtsi__  
  
  
### 4a - Building the kernel  
  
&nbsp;&nbsp;&nbsp;&nbsp;- modify the ___socfpga_adi_defconfig___ configuration file found in ___linux/arch/arm/configs___  in __altera_4.6__ branch _(?? A version does exist in altera_4.9 but does not include any jesd/converter drivers ??)_  
  

&nbsp;&nbsp;&nbsp;&nbsp;- Use the __altera_4.9__ branch in the adi linux tree  _(??? Need a branch that includes the ad9371 driver source in linux/drivers/adc/iio)_  
  
  
### 4b - Kernel and Device tree build instructions 
  
&nbsp;&nbsp;&nbsp;&nbsp;<b>a - Setting up the tool chain</b>  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Download the Linaro toolchain: https://releases.linaro.org/components/toolchain/binaries/latest-
5/arm-linux-gnueabi/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz  
  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Create a directory to extract the toolchain to  

            mkdir ~/gcc-linaro  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Change into the new directory  

            cd ~/gcc-linaro  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. Extract the toolchain  

            tar xzf ~/Downloads/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. Create simple script to setup the build in environment script to setup the build in environment.
Call it env.sh in ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi  

            #!/bin/bash
            DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"
            export ARCH=arm
            export PATH="${DIR}/bin:${PATH}"
            export CROSS_COMPILE=arm-linux-gnueabi-  
  

&nbsp;&nbsp;&nbsp;&nbsp;<b>b - Building the Kernel and Device Tree</b>
  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Source the environment  

            . ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Clone the git repo  

            git clone https://github.com/dvincelette/linux.git git status  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Change into the new repo  
  
            cd linux  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. Check out the Altera 4.9 branch  
  
            git checkout altera_4.9  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. Set the defconfig  

            make socfpga_adi_defconfig  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. Build the kernel  
  
            make zImage  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7. Build the device tree blob  

            make mitysom_a10s_devkit_adrv9371.dtb  
  

#### Dan Vincelette github repository  

linux: https://github.com/dvincelette/linux branch: altera_4.9  

hdl: https://github.com/dvincelette/hdl  branch: cl_dev  
 
### 6 - Verification of Process - Rick Matsick  
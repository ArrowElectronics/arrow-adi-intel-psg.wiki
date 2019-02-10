# Table of Contents

1. [Build with provided Virtual Machine](#build-with-provided-virtual-machine)
2. [Build with user Linux Host](#build-with-user-linux-host) 

# Build with provided Virtual Machine  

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

# Build with user Linux Host  
  
&nbsp;&nbsp;&nbsp;&nbsp;<b>a - Setting up the tool chain</b>  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Download the Linaro toolchain: https://releases.linaro.org/components/toolchain/binaries/latest-5/arm-linux-gnueabi/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz  
  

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
  
<br><br>
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Build-the-Example-Design)**  
**[Return to ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)**  

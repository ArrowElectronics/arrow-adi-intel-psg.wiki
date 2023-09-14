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

4. Check out the Altera 5.4 branch  
  
        $ git checkout altera_5.4  
  
5. Set the defconfig  

        $ make socfpga_adi_defconfig  
  
6. Build the kernel  
  
        $ make zImage  
  
7. Build the device tree blob  

        $ make mitysom_a10s_devkit_gen2_adrv9002.dtb 

---

**[Next - Build uboot](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-uboot)**
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-the-Example-Design)**  
**[Return to ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-User-Guide)**  

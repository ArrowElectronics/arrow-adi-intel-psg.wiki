# Table of Contents

As a prerequisite the [hdl must be built](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Build-HDL) and referenced when creating a custom version of uboot.

1. [Build with provided Virtual Machine](#build-with-provided-virtual-machine)
2. [Build with user Linux Host](#build-with-user-linux-host) 

## Build with provided Virtual Machine  
1. Open an embedded command shell   

        $ ./intelFPGA/18.0/embedded/embedded_command_shell.sh  
  
2. Launch bsp-editor  

        $ bsp-editor 
  
3. Create a new BSP  
  
        File --> New HPS BSP  

4. Reference the Preloader settings directory  

        Navigate to the hdl project hps_isw_handoff sub directory. Select "Open", then select "OK". 
        Select "Generate" to create the uboot project. Select "Exit" to close bsp-editor.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/hps_isw_handoff.png" width="400" /> 
  
5. Build uboot

        $ cd <hdl repository>/hdl/project/adrv9371x/mitysom_a10s/software/uboot
        $ make  
  
6. uboot_w_dtb-mkpimage.bin is located in the uboot_bsp directory 
  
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
### b - Building uboot  
  

1. Open an embedded command shell   

        $ ./intelFPGA/18.0/embedded/embedded_command_shell.sh  
  
2. Launch bsp-editor  

        $ bsp-editor 
  
3. Create a new BSP  
  
        File --> New HPS BSP  

4. Reference the Preloader settings directory  

        Navigate to the hdl project hps_isw_handoff sub directory. Select "Open", then select "OK". 
        Select "Generate" to create the uboot project. Select "Exit" to close bsp-editor.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/hps_isw_handoff.png" width="400" /> 
  
5. Build uboot

        $ cd <hdl repository>/hdl/project/adrv9371x/mitysom_a10s/software/uboot
        $ make  
  
6. uboot_w_dtb-mkpimage.bin is located in the uboot_bsp directory 
  
<br><br>
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Build-the-Example-Design)**  
**[Return to ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)**  

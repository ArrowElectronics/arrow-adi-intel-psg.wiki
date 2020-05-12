# Table of Contents

As a prerequisite the [hdl must be built](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9009-Platform-Build-HDL) and referenced when creating a custom version of uboot.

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

        If compiling the HDL on Windows, copy <install path>/hdl/projects/adrv9009/mitysom_a10s_gen2 folder to the VM.
        Caution : Do not link from the VM to the Windows file system.
        Navigate to the hdl project hps_isw_handoff sub directory. Select "Open", then select "OK".

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/hps_isw_handoff_adrv9009.png" width="400" hspace="50" /> 

5. Specify the rbf file  

        uboot will read the FPFA image Raw Binary File (RBF) from the FAT partition of the SD card. 
        Enter the filename exactly as shown in the image below - adrv9009_mitysom_a10s.rbf. 
        Select "Generate" to create the uboot project. Select "Exit" to close bsp-editor.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/bsp-editor-rbf_adrv9009.png" width="400" hspace="50" />  

6. Apply custom uboot patch

        $ cd <copy location>/mitysom_a10s_gen2/software/uboot_bsp
        $ make patch-apply

7. Build uboot

        $ make  
  
8. uboot_w_dtb-mkpimage.bin is located in the uboot_bsp directory 
  
## Build with user Linux Host  
### a - Setting up the tool chain  
  
1. Download the [Intel SoC FPGA Embedded Development Suite](http://fpgasoftware.intel.com/soceds/18.0/?edition=standard&platform=linux&download_manager=dlm3)  
  

2. Follow the download and install instructions
 

### b - Building uboot  
  

1. Open an embedded command shell   

        $ ./intelFPGA/18.0/embedded/embedded_command_shell.sh  
  
2. Launch bsp-editor  

        $ bsp-editor 
  
3. Create a new BSP  
  
        File --> New HPS BSP  

4. Reference the Preloader settings directory  

        Copy <install path>/hdl/projects/adrv9009/mitysom_a10s_gen2 folder from the Windows build machine to the Linux host         
        Navigate to the hdl project hps_isw_handoff sub directory. Select "Open", then select "OK". 
        
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/hps_isw_handoff_adrv9009.png" width="400" hspace="50"/> 

5. Specify the rbf file  

        uboot will read the FPFA image Raw Binary File (RBF) from the FAT partition of the SD card. 
        Enter the filename exactly as shown in the image below - adrv9009_mitysom_a10s.rbf. 
        Select "Generate" to create the uboot project. Select "Exit" to close bsp-editor.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/bsp-editor-rbf_adrv9009.png" width="400" hspace="50"/> 
  
6. Apply custom uboot patch

        $ cd <copy location>/mitysom_a10s_gen2/software/uboot_bsp
        $ make patch-apply

7. Build uboot

        $ make  
  
8. uboot_w_dtb-mkpimage.bin is located in the uboot_bsp directory 
  
<br><br>

**[Next - Update the SD Card](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9009-Platform-Build-Update-the-SD-Card)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9009-Platform-Build-the-Example-Design)**  
**[Return to ADRV9009 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9009-Platform-User-Guide)**  

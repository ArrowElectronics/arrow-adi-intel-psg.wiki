As a prerequisite the [hdl must be built](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Build-HDL) and referenced when creating a custom version of uboot.

1. Open a shell (Ctrl+Alt+T)
  
1. Setup up the environment for the Bootloader build. 

        $ ~/intelFPGA_lite/18.1/embedded/embedded_command_shell.sh   
  
1. Launch bsp-editor  

        $ bsp-editor 
  
1. Create a new BSP  
  
        File --> New HPS BSP  

1. Reference the Preloader settings directory  

        Navigate to the /home/soceds/adrv9002/hdl/projects/adrv9002/mitysom_a10s_gen2/hps_isw_handoff sub directory.   

        Select "Open", then select "OK".

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/hps_isw_handoff_adrv9009.png" width="400" hspace="50" /> 

6. Specify the rbf file  

        uboot will read the FPFA image Raw Binary File (RBF) from the FAT partition of the SD card. 
        Enter the filename exactly as shown in the image below - adrv9002_mitysom_a10s.rbf. 
        Select "Generate" to create the uboot project. Select "Exit" to close bsp-editor.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/bsp-editor-rbf_adrv9009.png" width="400" hspace="50" />  

7. Apply custom uboot patch

        $ cd /home/soceds/adrv9002/hdl/projects/adrv9002/mitysom_a10s_gen2/software/uboot_bsp
        $ make patch-apply

8. Build uboot

        $ make  
  
9. uboot_w_dtb-mkpimage.bin is located in the uboot_bsp directory 
  
 
---

**[Next - Update the SD Card](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-Update-the-SD-Card)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-the-Example-Design)**  
**[Return to ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-User-Guide)**  

In the previous sections methods are described to build the FPGA image, the Linux kernel, the Linux devicetree and finally the uboot image. These files must be copied to the SD card in order for the system to boot. The following steps describe how to implement this.

# Table of Contents

Follow the steps in the order shown below.

1. [Copy the uboot image to the SD card](#copy-the-uboot-image-to-the-sd-card)

### Copy the uboot image to the SD card

 Note: This must be done on a Linux host. The instructions below assume that an partitioned SD card is being used. The easiest way to achieve this is to copy the complete SD card image as described [here](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(ADRV9371)).

 Exercise caution: dd targeted at an incorrect drive letter can brick your computer.

1. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where 'x' represents the actual letter (a,b,c,d etc)  
  
        $ cat /proc/partitions  

2. Navigate to the uboot image folder

        $ cd <hdl-repo-directory>/hdl/projects/adrv9371x/mitysom_a10s/software/uboot_bsp
 
3. Use _dd_ utility to write the uboot image to the SD card binary partition. Use _soceds1_ as the password when prompted.  
  
        $ $ sudo dd if=uboot_w_dtb-mkpimage.bin of=/dev/sdx3 bs=64k seek=0  

5. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

6. Eject the mounted drive before removing the SD card media.  









**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Build-the-Example-Design)**  
**[Return to ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)**
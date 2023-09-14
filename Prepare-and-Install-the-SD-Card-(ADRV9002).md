
# Table of Contents
1. [Copy the bootable image to the SD card using a Linux host](#copy-the-bootable-image-to-the-sd-card-using-a-linux-host)
2. [Copy the bootable image to the SD card using a Windows host](#copy-the-bootable-image-to-the-sd-card-using-a-windows-host)

## Prepare and Install the SD Card

This can be done with a Linux or Windows host. Both sets of instructions are listed below.
Follow the instructions included in the case in which your kit was shipped to determine whether this step is required. Or check the contents of the SD card on your host file system.  If you don't see the image already installed, then proceed with the instructions below.  Otherwise you may skip this step and go to __[Install Required Hardware](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Hardware-(ADRV9002))__  

### Copy the bootable image to the SD card using a Linux host

 ***Exercise caution: _dd_ targeted at an incorrect drive letter can brick your computer!***

1. Download the SD card image [mitysom_a10_gen2_adrv9002_12012022_lvds.tar.gz](https://datastormdaq.s3.us-east-2.amazonaws.com/mitysom_a10_gen2_adrv9002_12012022_lvds.tar.gz)

2. Extract the SD card image from the binaries archive.  
  
        $ tar -xvzf mitysom_a10_gen2_adrv9002_12012022_lvds.tar.gz  
  

3. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where ___x___ represents the actual letter (_a,b,c,d_ etc)  
  
        $ cat /proc/partitions  
 
4. Use _dd_ utility to write the SD image to the SD card. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=mitysom_a10_gen2_adrv9002_12012022_lvds.img of=/dev/sdx bs=512  

5. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

6. Eject the mounted drive before removing the SD card media.

### Copy the bootable image to the SD card using a Windows host
1. Download the SD card image [mitysom_a10_gen2_adrv9002_12012022_lvds.tar.gz](https://datastormdaq.s3.us-east-2.amazonaws.com/mitysom_a10_gen2_adrv9002_12012022_lvds.tar.gz)

2. Extract the SD card image from the binaries archive using a _BASH_ shell  
  
        $ tar -xvzf mitysom_a10_gen2_adrv9002_12012022_lvds.tar.gz 

3. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

5. Select the ___Image File___. Navigate to _mitysom_a10_gen2_adrv9002_12012022_lvds.img_

6. Press the ___Write___ button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" hspace="40"/>

---

__[Next- Install Required Hardware](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Hardware-(ADRV9002))__  

[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Quick-Start-Guide)

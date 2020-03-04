## NOTE: Please observe which version of the iWave&trade; Carrier Card you have by clicking [here](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iWave-DAQ2-Platforms).

# Table of Contents
1. [Copy the bootable image to the SD card using a Linux host](#copy-the-bootable-image-to-the-sd-card-using-a-linux-host)
2. [Copy the bootable image to the SD card using a Windows host](#copy-the-bootable-image-to-the-sd-card-using-a-windows-host)

## Prepare and Install the SD Card

This can be done with a Linux or Windows host. Both sets of instructions are listed below.

### Copy the bootable image to the SD card using a Linux host

 ***Exercise caution: _dd_ targeted at an incorrect drive letter can brick your computer.***

1. Download the SD card image
 
      **Legacy 1.1 carrier card**
[iwg24d_daq2_lc_11_20191205r1.img.tar.gz](https://s3.amazonaws.com/arrow_sjk/iwg24d_daq2_lc_11_20191205r1.img.tar.gz)

      **Legacy 2.0 carrier card** 
[iwg24d_daq2_lc_20_20191205r1.img.tar.gz](https://s3.amazonaws.com/arrow_sjk/iwg24d_daq2_lc_20_20191205r1.img.tar.gz)

      **Custom 2.0 carrier card (coming soon)** 
[iwg24d_daq2_cc_20_20200304r1.img.tar.gz](https://s3.amazonaws.com/arrow_sjk/iwg24d_daq2_cc_20_20200304r1.img.tar.gz)

2. Extract the SD card image from the binaries archive. 

        $ tar -xvzf iwg24d_daq2_lc_11_20191205r1.img.tar.gz     for Legacy 1.1 carrier card
 
        $ tar -xvzf iwg24d_daq2_lc_20_20191205r1.img.tar.gz     for Legacy 2.0 carrier card
 
        $ tar -xvzf iwg24d_daq2_cc_20_20200304r1.img.tar.gz     for Custom 2.0 carrier card

3. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where ___x___ represents the actual letter (_a,b,c,d_ etc)  
  
        $ cat /proc/partitions  
 
4. Use _dd_ utility to write the SD image to the SD card. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=iwg24d_daq2_lc_11_20191205r1.img of=/dev/sdx bs=512     for Legacy 1.1 carrier card

        $ sudo dd if=iwg24d_daq2_lc_20_20191205r1.img of=/dev/sdx bs=512     for Legacy 2.0 carrier card

        $ sudo dd if=iwg24d_daq2_cc_20_20200304r1.img of=/dev/sdx bs=512     for Custom 2.0 carrier card

5. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

6. Eject the mounted drive before removing the SD card media.

### Copy the bootable image to the SD card using a Windows host
1. Download the SD card image
 
      **Legacy 1.1 carrier card** 
[iwg24d_daq2_lc_11_20191205r1.img.tar.gz](https://s3.amazonaws.com/arrow_sjk/iwg24d_daq2_lc_11_20191205r1.img.tar.gz)

      **Legacy 2.0 carrier card** 
[iwg24d_daq2_lc_20_20191205r1.img.tar.gz](https://s3.amazonaws.com/arrow_sjk/iwg24d_daq2_lc_20_20191205r1.img.tar.gz)

      **Custom 2.0 carrier card (coming soon)** 
[iwg24d_daq2_cc_20_20200304r1.img.tar.gz](https://s3.amazonaws.com/arrow_sjk/iwg24d_daq2_cc_20_20200304r1.img.tar.gz)

2. Extract the SD card image from the binaries archive. 

        $ tar -xvzf iwg24d_daq2_lc_11_20191205r1.img.tar.gz     for Legacy 1.1 carrier card
 
        $ tar -xvzf iwg24d_daq2_lc_20_20191205r1.img.tar.gz     for Legacy 2.0 carrier card 
 
        $ tar -xvzf iwg24d_daq2_cc_20_20200304r1.img.tar.gz     for Custom 2.0 carrier card 

3. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

5. Select the ___Image File___. 

   Navigate to _iwg24d_daq2_lc_11_20191205r1.img_   for **Legacy 1.1 carrier card**

   Navigate to _iwg24d_daq2_lc_20_20191205r1.img_   for **Legacy 2.0 carrier card**

   Navigate to _iwg24d_daq2_cc_20_20200304r1.img_   for **Custom 2.0 carrier card**

6. Press the ___Write___ button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" hspace="40"/>

<br><br>  

__[Next- Install Required Hardware](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Hardware-(AD-FMCDAQ2))__  
<br>
[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-Quick-Start-Guide)

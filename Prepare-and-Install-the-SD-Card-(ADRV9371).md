# Table of Contents
1. [Copy the bootable image to the SD card using a Linux host](#copy-the-bootable-image-to-the-sd-card-using-a-linux-host)
2. [Copy the bootable image to the SD card using a Windows host](#copy-the-bootable-image-to-the-sd-card-using-a-windows-host)

## Prepare and Install the SD Card

This can be done with a Linux or Windows host. Both sets of instructions are listed below.

### Copy the bootable image to the SD card using a Linux host

 Excercise caution: dd targeted at an incorrect drive letter can brick your computer.

1. Download the SD card image [mitysom_a10_9371_20190212r1.tar.gz](https://s3.amazonaws.com/arrow_sjk/mitysom_a10_9371_20190212r1.tar.gz)

2. Extract the SD card image from the binaries archive.
```sh
$ tar -xvzf mitysom_a10_9371_20190212r1.tar.gz
```
3. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as /dev/sdx/ where 'x' represents the actual letter (a,b,c,d etc) 
```sh
$ cat /proc/partitions 
```
4. Use dd utility to write the SD image to the SD card. Use soceds1 as the password when prompted.
```sh 
$ sudo dd if=mitysom_a10_9371_20190212rev3.img of=/dev/sdx bs=512
```
5. Use sync utility to flush the changes to the SD card.
```sh 
$ sudo sync
```
### Copy the bootable image to the SD card using a Windows host
1. Download the SD card image [mitysom_a10_9371_20190212r1.tar.gz](https://s3.amazonaws.com/arrow_sjk/mitysom_a10_9371_20190212r1.tar.gz)

2. Extract the SD card image from the binaries archive using a BASH shell
```sh
$ tar -xvzf mitysom_a10_9371_20190212r1.tar.gz
```
3. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

5. Select the Image File. Navigate to mitysom_a10_9371_20190212rev3.img

6. Press the write button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" />


[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Quick-Start-Guide)

In the previous sections methods are described to build the FPGA image, the Linux kernel, the Linux devicetree and finally the uboot image. These files must be copied to the SD card in order for the system to boot. The following steps describe how to implement this. The instructions below assume that a partitioned SD card is being used. The easiest way to achieve this is to copy the complete SD card image as described [here](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(ADRV9002)).

# Table of Contents

1. [Insert the SD card adapter](#insert-the-sd-card-adapter)
1. [Prepare and Install the SD Card](#prepare-and-install-the-sd-card)
1. [Copy the uboot image to the SD card](#copy-the-uboot-image-to-the-sd-card)
1. [Copy the FPGA image to the SD card](#copy-the-fpga-image-to-the-sd-card)
1. [Copy the Linux kernel image to the SD card](#copy-the-linux-kernel-image-to-the-sd-card)
1. [Copy the devicetree file to the SD card](#copy-the-devicetree-file-to-the-sd-card)
1. [Eject the SD card adapter](#eject-the-sd-card-adapter)

## Insert the SD card adapter

Determine the device associated with the SD card on the host. Run the command below **before and after** inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where ___x___ represents the actual letter (_a,b,c,d_ etc). Substitute the letter x with the actual letter in the dd commands listed below. 
  
        $ cat /proc/partitions

- Insert the Micro SD Card into the USB to Micro SD card Adapter. 
- Plug the USB Adapter into the host PC. 
- The VM will detect the Adapter and ask the user to choose where it should be connected   

        Choose "Connect to a virtual machine" and select OK

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/gsrd_files/usb_drive_connect.png" width="400" hspace="40"/>

Two file manager windows will open in the VM. The first called BOOT represents the FAT partition. The second called rootfs represents the Linux root file system partition. Close this partition (by clicking on the 'X' in the top left part of the window) since it will not be utilized

## Prepare and Install the SD Card

### Copy the root filesystem to the SD card

 ***Exercise caution: _dd_ targeted at an incorrect drive letter can brick your computer!***

1. Open a shell (Ctrl+Alt+T)

1. Download the SD card image by clicking on the following hyperlink [tei0022_gsrd_20220310.tar.gz](https://datastormdaq.s3.us-east-2.amazonaws.com/tei0022_gsrd_20220310.tar.gz). Choose the option to __Save the File__. The file will be placed in the __Downloads__ folder. Allow a few minutes for the download to complete. 

1. Extract the SD card image from the binaries archive. 
  
        $ tar -xvzf ~/Downloads/tei0022_gsrd_20220310.tar.gz  -C ~/Downloads
  
1. Use _dd_ utility to write the SD image to the SD card. Use _soceds1_ as the password when prompted. Substitute the letter x with the actual drive letter discovered above.
  
        $ sudo dd if=~/Downloads/tei0022_gsrd_20220310.img of=/dev/sdx bs=1M status=progress

1. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

## Copy the uboot image to the SD card

 Note: This must be done on a Linux host.

 Exercise caution: dd targeted at an incorrect drive letter can brick your computer.

1. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where 'x' represents the actual letter (a,b,c,d etc)  
  
        $ cat /proc/partitions  

2. Navigate to the uboot image folder

        $ cd <hdl-repo-directory>/hdl/projects/adrv9002/mitysom_a10s_gen2/software/uboot_bsp
 
3. Use _dd_ utility to write the uboot image to the SD card binary partition. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=uboot_w_dtb-mkpimage.bin of=/dev/sdx3 bs=64k seek=0  

5. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

6. Eject the mounted drive before removing the SD card media. 

## Copy the FPGA image to the SD card

### Convert the FPGA image file to the Raw Binary Format (RBF)

#### Note: this is to be done on Windows or Linux, but NOT on VM.

1. Open a Nios II Embedded Command Shell

2. Navigate to the FPGA image folder

        $ cd <hdl-repo-directory>/hdl/projects/adrv9002/mitysom_a10s_gen2 

3. Convert the FPGA image file to the RBF format

        $ quartus_cpf -c -o bitstream_compression=on adrv9002_mitysom_a10s.sof adrv9002_mitysom_a10s.rbf

### Copy the RBF file to the SD card

#### Note: this is to be done on Windows or Linux, but NOT on VM.

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu or 'Windows Explorer' in Windows. Navigate to the SD card FAT partition in the browser.

3. Open a second File browser. Navigate to the FPGA image folder

        $ cd <hdl-repo-directory>/hdl/projects/adrv9002_gen2/mitysom_a10s

4. Drop and drag the adrv9002_mitysom_a10s.rbf file to the FAT partition of the SD card. 

5. Eject the mounted drive before removing the SD card media if using a Linux host.

## Copy the Linux kernel image to the SD card

#### Note: This must be done on a Linux host.

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu. Navigate to the SD card FAT partition in the browser.

3. Open a second File browser. Navigate to the kernel image folder located at &lt;linux-repo-directory&gt;/linux/arch/arm/boot

4. Drop and drag the zImage file to the FAT partition of the SD card.

5. Eject the mounted drive before removing the SD card media.

## Copy the devicetree file to the SD card

#### Note: This must be done on a Linux host.

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu. Navigate to the SD card FAT partition in the browser.

3. Open a second File browser. Navigate to the devicetree image folder located at &lt;linux-repo-directory&gt;/linux/arch/arm/boot/dts

4. Drop and drag the mitysom_a10s_devkit_gen2_adrv9002.dtb file to the FAT partition of the SD card.

5. Eject the mounted drive before removing the SD card media.

## Eject the SD card adapter

**Note : Never remove the SD card media from the Linux host before it has been ejected.** 

To Eject the media :

- Click on the eject button in the file manager partition named BOOT

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/gsrd_files/eject.png" width="200" hspace="40"/>

<br><br>

---

**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-the-Example-Design)**  
**[Return to ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-User-Guide)**  

## Install Required Hardware
The ADRV9375 Evaluation Platform is comprised of three (3) components:
* Analog Devices [ADRV9375-W/PCBZ]&trade; data converter board
* Critical Link [MitySOM-A10S&trade; development kit] p/n: 80-001201 (includes MitySOM-A10S SOM p/n: 80-001124, Fansink, Ethernet cable, and AC/DC 12V@5A Power Supply)
* (2) 9" [RG316 SMA RF Cable]

### Assemble the Hardware

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/kit_assembled.png" width="800" hspace="40"/>

* #### Install the included Fansink

1. Remove the backing from the underside of the heatsink to expose the thermal pad.
2. Position the fansink on the Arria-10 with the 2-clip side closest to J3, the fan header. Make sure the 2-clip feet are under the FPGA.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Fansink_2-clip.png" width="200" hspace="40"/>

3. Insert the 2-tab side of the provided fansink tool into the available slots on the clip and pull the handle up while pressing the clip down until it clicks under the FPGA.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Fansink_1-clip.png" width="200" hspace="40"/>

4. Plug the fan into J3.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/fansink_j1.png" width="200" hspace="40"/>


<br></br>

* #### Plug the ADRV9375 board ![1](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png)  into the FMC (J300) connector on the Critical Link carrier card.

* #### Connect the 12VDC power source ![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png) to P700 of the Critical Link Carrier board.

* #### Connect the Ethernet cable ![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png) between J400 and a PC.

<!--
* #### Connect the microUSB cable (#X) between the J600 ___CONSOLE___  and a PC.
-->

* #### Connect an RG316 SMA RF Cable between J306 ![6](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png) and J201 ![7](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png) of the ADRV9375 board.

* #### Connect an RG316 SMA RF Cable between J305 ![8](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png) and J200 ![9](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_9.png) of the ADRV9375 board.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/RF_Cables.PNG" width="300" />

* #### Ensure that the ***SOM POWER*** ![11](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_11.png) slide switch is in the ***5V*** position.

* #### Ensure that the ***BOOT MEDIA*** ![10](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_10.png) slide switch ___S200___ is in the ***uSD*** position.

* #### [Prepare the microSD card](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(ADRV9375)) containing the software image and plug it into the slot on the bottom side of the SOM board.

* #### Slide the **POWER** switch ![5](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png) to the **ON** position.  
  
<br><br>  
__[Next- Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(ADRV9375))__
<br>  
[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Quick-Start-Guide)

[ADRV9375-W/PCBZ]: <https://www.arrow.com/en/products/adrv9375-wpcbz/analog-devices>
[MitySOM-A10S&trade; development kit]: <https://www.arrow.com/en/products/80-001201/critical-link>
[RG316 SMA RF Cable]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>

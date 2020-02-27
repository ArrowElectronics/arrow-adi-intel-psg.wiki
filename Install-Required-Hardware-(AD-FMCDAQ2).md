## Install Required Hardware
The AD-FMCDAQ2&trade; Evaluation Platform is comprised of three (3) components:
* Analog Devices [AD-FMCDAQ2-EBZ]&trade; data converter board
* iWave [IW-G24D&trade; development kit] (includes iWave iW-RainboW-G24M
Intel Arria 10 SoC SOM; SOM p/n: iW-G24M-CU2F-4E002G-S008G-LEI, Fansink, Ethernet cable, and AC/DC 12V@5A Power Supply)
* (2) 9" [RG316 SMA RF Cable]

### Assemble the Hardware

<!--
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/kit_assembled-daq2.png" width="800" hspace="40"/>
-->
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/kit_assembled-daq2_2.png" width="800" hspace="40"/>

<br><br>
<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Plug the <b>AD-FMCDAQ2&trade; board</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle">  into the FMC  connector on the iWave carrier card.</p>
<p>&nbsp;&nbsp;&nbsp; &#x25CF; &nbsp;Connect the <b>12VDC power source</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle"> to the power jack of the iWave Carrier board </p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF; &nbsp;Connect the <b>Ethernet cable</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png" valign="middle"> between the Ethernet connector and a PC</p>

<!--
* #### Connect the microUSB cable (#X) between the J600 ___CONSOLE___  and a PC.
-->

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Connect an RG316 SMA RF Cable between IN_A <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png" valign="middle"> and OUT_A <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png" valign="middle"> of the AD-FMCDAQ2 board.</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Connect an RG316 SMA RF Cable between IN_B <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png" valign="middle"> and OUTB <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_9.png" valign="middle"> of the AD-FMCDAQ2&trade; board.</p>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/RF_Cables-daq2.png" width="300" hspace="80" />
<br><br>  

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;<a href="https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(AD-FMCDAQ2)">Prepare the microSD card</a> containing the software image and plug it into the slot on the bottom side of the SOM board.</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Slide the <b><i>POWER</i></b> switch <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle"> to the <b><i>ON</i></b> position.</p>  
  

<br></br>

<!--  
* #### Plug the AD-FMCDAQ2 board ![1](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png)  into the FMC (J300) connector on the Critical Link carrier card.

* #### Connect the 12VDC power source ![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png) to P700 of the Critical Link Carrier board.

* #### Connect the Ethernet cable ![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png) between J400 and a PC.
-->    

<!--
* #### Connect the microUSB cable (#X) between the J600 ___CONSOLE___  and a PC.
-->
<!--  
* #### Connect an RG316 SMA RF Cable between J306 ![6](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png) and J201 ![7](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png) of the AD-FMCDAQ2 board.

* #### Connect an RG316 SMA RF Cable between J305 ![8](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png) and J200 ![9](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_9.png) of the AD-FMCDAQ2 board.



* #### [Prepare the microSD card](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(AD-FMCDAQ2)) containing the software image and plug it into the slot on the bottom side of the SOM board.

* #### Slide the **POWER** switch ![5](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png) to the **ON** position.  
-->  
<br><br>  
__[Next- Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(AD-FMCDAQ2))__
<br>  
[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-Quick-Start-Guide)

[AD-FMCDAQ2-EBZ]: <https://www.arrow.com/en/products/ad-fmcdaq2-ebz/analog-devices>
[IW-G24D&trade; development kit]: <https://www.iwavesystems.com/product/dev-kits/fpga/arria-fpga-fmc-dev-kit/arria-soc-fpga-fmc-kit.html>
[RG316 SMA RF Cable]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>

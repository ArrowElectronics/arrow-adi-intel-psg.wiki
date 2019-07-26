## Install Required Hardware
The ADRV9375&reg; Evaluation Platform is comprised of three (3) components:
* Analog Devices [ADRV9375-W/PCBZ]&reg; data converter board
* Critical Link [MitySOM-A10S&reg; development kit] p/n: 80-001201 (includes MitySOM-A10S SOM p/n: 80-001124, Fansink, Ethernet cable, and AC/DC 12V@5A Power Supply)
* (2) 9" [RG316 SMA RF Cable]

### Assemble the Hardware

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/kit_assembled.png" width="800" hspace="40"/>

* #### Install the included Fansink (if not installed already)

1. Remove the backing from the underside of the heatsink to expose the thermal pad.
2. Position the fansink on the Arria-10&reg; with the 2-clip side closest to J3, the fan header. Make sure the 2-clip feet are under the FPGA.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Fansink_2-clip.png" width="200" hspace="40"/>

3. Insert the 2-tab side of the provided fansink tool into the available slots on the clip and pull the handle up while pressing the clip down until it clicks under the FPGA.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Fansink_1-clip.png" width="200" hspace="40"/>

4. Plug the fan into J3.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/fansink_j1.png" width="200" hspace="40"/>

<br><br>
<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Plug the <b>ADRV9375&reg; board</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle">  into the FMC (J300) connector on the Critical Link carrier card.</p>  

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Make sure the <b><i>POWER</i></b> switch <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle"> is in the <b><i>OFF</i></b> position.</p>  

<p>&nbsp;&nbsp;&nbsp; &#x25CF; &nbsp;Connect the <b>12VDC power source</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle"> to <b>P700</b> of the Critical Link Carrier board </p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF; &nbsp;Connect the <b>Ethernet cable</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png" valign="middle"> between <b>J400</b> and a PC</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Connect an RG316 SMA RF Cable between <b>J306</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png" valign="middle"> and <b>J201</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png" valign="middle"> of the ADRV9371&reg; board.</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Connect an RG316 SMA RF Cable between <b>J305</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png" valign="middle"> and <b>J200</b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_9.png" valign="middle"> of the ADRV9375&reg; board.</p>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/RF_Cables.PNG" width="300" />
<br><br>  

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Ensure that the <b><i>SOM POWER</i></b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_11.png" valign="middle"> slide switch is in the <b><i>5V</i></b> position.</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Ensure that the <b><i>BOOT MEDIA</i></b> <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_10.png" valign="middle"> slide switch <b><i>S200</i></b> is in the <b><i>uSD</i></b> position.</p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;<a href="https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Prepare-and-Install-the-SD-Card-(ADRV9375)">Prepare the microSD card</a> containing the software image and plug it into the slot on the bottom side of the SOM board <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png" valign="middle"></p>

<p>&nbsp;&nbsp;&nbsp; &#x25CF;  &nbsp;Slide the <b><i>POWER</i></b> switch <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle"> to the <b><i>ON</i></b> position.</p>  
  

<br></br>


  
<br><br>  
__[Next- Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(ADRV9375))__
<br>  
[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Quick-Start-Guide)

[ADRV9375-W/PCBZ]: <https://www.arrow.com/en/products/adrv9375-wpcbz/analog-devices>
[MitySOM-A10S&trade; development kit]: <https://www.arrow.com/en/products/80-001201/critical-link>
[RG316 SMA RF Cable]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>

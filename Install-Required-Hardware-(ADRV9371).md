## Install Required Hardware
The ADRV9371 Platform is comprised of three (3) components:
1. Analog Devices [ADRV9371-W/PCBZ] data converter board
2. Critical Link [MitySOM-A10S development kit] p/n: 80-001201 (includes MitySOM-A10S SOM p/n: 80-001124, Ethernet cable, and AC/DC 12V@5A Power Supply)
3. (2) 9" [RG316 SMA RF Cables]

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/kit_numbered.PNG" width="800" />

### Assemble the Hardware
* Plug the ADRV9371 board into the FMC (J300) connector on the Critical Link carrier card.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/kit_assembled.png" width="800" />


* Connect an RF Cables for loopback operation between J305 and J200 for the TX1/RX1 and between J306 and J201 for the TX2/RX2 channel as shown in Fig below:

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/RF_Cables.PNG" width="800" />


* Connect the 12VDC power source to P700 of the Critical Link Carrier board and slide the **POWER** switch to the **ON** position.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/P700_num.PNG" width="400" />

* Connect the Ethernet cable between the PC and J400 of the Critical Link Carrier board.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/J400_num.PNG" width="400" />


[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Quick-Start-Guide)

[ADRV9371-W/PCBZ]: <https://www.arrow.com/en/products/adrv9371-wpcbz/analog-devices>
[MitySOM-A10S development kit]: <https://www.arrow.com/en/products/80-001201/critical-link>
[RG316 SMA RF Cables]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>
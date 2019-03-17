<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/assembled_kit_n.png" width="800" hspace="40"/>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9375_platform_bd_n.PNG" width="800" hspace="40"/>

The ADRV9375&trade; Platform uses 3 boards to implement a JESD204B interface between the IntelPSG Arria-10's&trade; HPS and the AD9375&trade;.

<br><br>

# Table of Contents

![1](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png)  [Critical Link MitySOM-A10S&trade; Development Kit](#critical-link-mitysom-a10s-development-kit)

![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png)  [Critical Link MitySOM-A10S&trade; System On Module](#critical-link-mitysom-a10s-system-on-module)

![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png)  [Analog Devices ADRV9375-W/PCBZ&trade; Development Board](#analog-devices-adrv9375-wideband-pcbz-development-board)

<br><br>


## [Critical Link MitySOM-A10S&trade; Development Kit (P/N: 80-001201)](https://www.criticallink.com/product/mitysom-a10s-development-kit/) 

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10S_DK_n.png" width="700" hspace="40"/>

The Critical Link MitySOM-A10S&trade; Development Kit is comprised of 2 boards, a SOM and a carrier board. The MitySOM-A10S&trade; SOM plugs into the carrier board via 2 connectors, a hirose 144-pin, and a VITA-57 HPC FMC connector.

The major components of the Critical Link MitySOM-A10S&trade; Development Kit are identified by numbers:

![1](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png)  [MitySOM-A10S&trade;](#critical-link-mitysom-a10s-system-on-module)

![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png)  Ethernet RJ-45 interface

![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png)  USB-OTG interface

![4](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png)  USB-serial interface

![5](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png)  FMC loopback interfaces supporting gigabit transceivers, LVDS and single-ended I/Os

![6](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png)  PCIe x8 edge connector (optional). Dev kit with this option P/N: 80-001181

![7](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png)  Power management

<br><br>

## [Critical Link MitySOM-A10S&trade; System On Module](https://www.CriticalLink.com/product/mitysom-a10s/)

The Critical Link MitySOM-A10S&trade; system on a module featuring the Intel Arria10 SoC&trade;  (system on a chip) with dual core Arm Cortex&trade; A9 32-bit RISC processors is a highly-configurable, medium-form-factor module.  In addition to the processor, the module includes on-board power supplies, two DDR4 RAM memory subsystems, optional eMMC, micro SD card, a fan controller, RTC, a USB 2.0 on the go (OTG) port, and a temperature sensor. The MitySOM-A10S&trade; provides a complete and flexible CPU infrastructure for highly integrated embedded systems.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10S_SOM_n.PNG" width="500" hspace="40"/>

The major components of the Critical Link MitySOM-A10S&trade; are identified by numbers:

![1](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png)  [Intel Arria 10 SoC&trade;](https://www.intel.com/content/www/us/en/products/programmable/soc/arria-10.html)
  - SX Processor:
    -	Dual ARM Cortex&trade; A9 MPU
    -	Up to 1500 MHz max clock speed
    -	Dual NEON SIMD Coprocessors
    -	32KB L1 Program Cache (per core)
    -	32KB L1 Data Cache (per core)
    -	512 KB L2 Cache (shared)
    -	Up to 138 User FPGA I/O pins
    -	Up to 4 additional HPS Only Pins
    -	Twelve 8 Gbps Transceiver Pairs
  - FPGA Fabric:
    - Up to 480K Logic Elements (LE)
    - 460MHx Global Clock
    - Up to 28Mb M20K Memory
    - Up to 4.3Mb MLAB Memory
    - Up To 1368 Floating Point Multipliers 
    - Up To 2736 Fixed Point Multipliers 
    - 32 Global Clock Networks 
    - Twelve 8Gbps Transceivers 
    - 1 x8 PCIe Hard IP Block (Up to Gen 3) 
    - 1 x4 Bonded Set 

![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png)  Bank 1: Up to 4GB DDR4 
      - 32-bits wide
      - 8.5GBps burst transfer rate shared with HPS

![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png)  Bank 2: Up to 2GB DDR4
      - 16-bits wide
      - 4.24GBps burst transfer rate

![4](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png)  JTAG connector on-module

![5](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png)  On board MicroSD Card Interface (bottom side)

![6](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png)  Optional eMMC

![7](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png)  Hirose 144-pin Board-to-Board Connector

![8](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png)  FMC (HPC) Board-to-Board Connector
 - Integrated Power Management
 - On Board USB 2.0 PHY
 - On Board RTC
 - 2 On-Board Temperature Sensors
 - Power, Reset and Clock Management

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/A10S_SOM_bd.PNG" width="700" hspace="40"/>

<br><br>

## [Analog Devices ADRV9375-Wideband PCBZ&trade; Development Board](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9375.html)

The ADRV9375-W/PRBZ&trade; FMC radio card features the [AD9375]&trade; highly integrated RF Transceiver. 
 
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADRV9375_TB_n.PNG" width="900" hspace="40"/>

![1](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png) [AD9375&trade; Integrated, Dual RF Transceiver](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD9375-Device-Architecture)
    - 2x Differential Transmit outputs
    - 2x Differential Receive Inputs
    - 2x Observation Receiver Inputs
    - 1x Sniffer Receiver Path Input
    - JESD2048B digital interface

![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png) [AD7291]&trade; - 8-Channel, I2C, 12-Bit SAR ADC with Temperature Sensor

![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png) EEPROM - Board ID

![4](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png) [AD9528]&trade; - JESD204B Clock Generator with 14 LVDS/HSTL Outputs

![5](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png) VCXO - 122.8MHz VCXO

![6](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png) [ADP5054]&trade; - Quad Buck Regulator PMIC

The develpment boardcomes with:
* Two 8GB SD cards:
    - One for Linux driver and IIO Scope (AD-FMC-SDCARD)
    - One for Windows-based GUI (ADRV9375&trade;-SDCARD)

The block diagram of the ADRV9375-W/PCBZ&trade; Eval board (below) shows the major components.  The clock is being sourced from the onboard 122.88MHz voltage controller crystal oscillator feeding the AD9528&trade; JESD204B clock generator which provides all of the clocks to both the AD9375&trade; module and the FMC connector, where it will route to the Critical Link MitySOM A10S&trade;.  Also shown is the ADP5054&trade; quad buck regulator integrated power solution powered by the FMC connector, the AD7291&trade; 8-channel, 12-bit SAR voltage sensor, and the hi-speed RX and Tx links connecting from the AD9375&trade; to the FMC connector.


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9375_bd.PNG" width="400" hspace="40"/>  
  
<br><br>  
  
[**Return to Board Architecture Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Board-Architecture#table-of-contents)  
  

[**Return to Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Architecture)

[AD9375]: <https://www.analog.com/en/products/ad9375.html>
[AD7291]: <https://www.analog.com/en/products/ad7291.html>
[AD9528]: <https://www.analog.com/en/products/ad9528.html>
[ADP5054]: <https://www.analog.com/en/products/adp5054.html>


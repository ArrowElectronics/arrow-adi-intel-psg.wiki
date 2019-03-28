# ___UNDER CONSTRUCTION___

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/daq2_dk_n.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/daq2_dk_bd_n.png" width="700" hspace="40"/>

The FMCDAQ2&trade; Platform uses 3 boards to implement a JESD204B interface between the IntelPSG Arria-10's&trade; HPS and the AD9144&trade; DAC and the AD9680&trade; ADC.

<br><br>

# Table of Contents

![1](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png)  [iWave IW-G24D-CU2F-4E002G-S008G-LCC&trade; Development Kit](#iWave-iw-g34d-cu2f-4e002g-s008g-lcc-development-kit)

![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png)  [iWave iW-RainboW-G24M&trade; SOM Board](#iw-rainbow-g24m-arria-10-som)

![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png)  [Analog Devices AD-FMCDAQ2-EBZ&trade; Evaluation Board](#analog-devices-ad-fmcdaq2-ebz-evaluation-board)

<br><br>

## [iWave IW-G24D-CU2F-4E002G-S008G-LCC&trade; Development Kit](https://www.verical.com/datasheet/iwave-systems-technologies-programmable-devices-development-tools-iw-g24d-cu2f-4e002g-s008g-lcc-5903608.pdf)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iWave Carrier Board_n.png" width="800" hspace="40"/>

<br><br>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iWave-RainboW-G24D_bd.png" width="800" hspace="40"/>


The iW-RainboW-G24D Arria 10SoC/FPGA Development Kit comprises of 2 boards, an [Arria 10 SoC/FPGA SOM](#iw-rainbow-g24m-Arria-10-som) and a [custom carrier card](#custom-carrier-board). The SOM plugs into the carrier board via 2 240-pin connectors.

The major components of the iWave Development Kit are identified by numbers:

- ![2](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png) 4x PCIex4 Connectors (for JESD204B not PCIe)
- ![3](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png) Gigabit Ethernet RJ45 (for HPS)
- ![4](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png)USB2.0 OTG (for HPS)
- ![5](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png)FPGA USB3.0 (USB Type C Connector)
- ![6](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png)12VDC Power Input Jack
- ![7](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png)20-pin HPS I/O Header
- ![8](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png) [iW-RainboW-G24M Arria 10 SOM](#iw-rainbow-g24m-arria-10-som)
- ![9](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_9.png) Up to 43 LVDS I/Os

<br><br>

### [iW-RainboW-G24M Arria 10 SOM](https://www.iwavesystems.com/arria-10-soc-som.html).

The SOM is equipped with 32-bit DDR4 memory support for HPS with optional ECC and 64-bit DDR4 support for FPGA. The Arria 10 development kit carrier board supports required set of features like FMC (HPC) connector & PCIex4 connectors to validate Arria 10 SoC/FPGA high speed transceivers and other On-Board connectors to validate Arria10 SoC HPS interfaces.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iWave-RainboW-G24M.png" width="400" hspace="40"/>


- SoC/FPGA:
    - Intel Arria10 SoC/FPGA
        - Compatible Arria10 SoC Family - SX270, SX320, SX480, SX570, SX660
          With upto 660K Logic Elements, 24 High Speed Transceivers and integrated Dual Core ARM Cortex A9 @ upto 1.5 Hz/Core Hard Processor System (HPS).
        - Compatible Arria10 FPGA Family - GX270, GX320, GX480, GX570, GX660, GX900, GX1150
          With upto 1150K Logic Elements and 24 High Speed transceivers

- Memory:
    - 1GB DDR4 SDRAM (32bit) with ECC for HPS/FPGA (Expandable)
    - MicroSD Connector for HPS booting
    - NAND Flash for HPS booting (Optional)
    - Configuration Flash for FPGA (Optional)
    - DDR4 RAM (64bit) from FPGA (Optional)

- Other On-SOM Features:
    - JTAG Header
    - FAN Header
    - FPGA AS Header (Optional)
    - FPGA Configuration Selection Switch (Optional)

- Board to Board 1 Interfaces:
    - FPGA High Speed Transceivers (upto 17.4Gbps) x 18
    - FPGA IOs & General Purpose Clocks - Bank2A
        - Up to 46 Single Ended IOs
        - One General Purpose Clock Input LVDS Pair/Single Ended
        - Two General Purpose Clock Output LVDS Pairs/Single Ended
    - FPGA IOs & General Purpose Clocks – Bank3A
        - Up to 47 Single Ended IOs
        - Two General Purpose Clock Input LVDS Pairs/Single Ended
        - Two General Purpose Clock Output LVDS Pairs/Single Ended

- Board to Board 2 Interfaces:
    - From HPS Block:
        - Gigabit Ethernet x 1 Port (through On-SOM Gigabit Ethernet PHY)
        - USB OTG x 1 Port (through On-SOM USB ULPI PHY)
        - Debug UART (UART0) x 1 Port
        - Data UART (UART1) x 1 Port (With CTS & RTS)
        - SPI x 1 Port
        - I2C x 1 Port
        - HPS GPIOs
        - HPS Warm Reset
    - From FPGA Block:
        - FPGA High Speed Transceivers (upto 17.4Gbps) x 6
        - FPGA IOs & General Purpose Clocks – Bank3B
        - Upto 24 LVDS IOs
        - Two General Purpose Clock Input LVDS Pairs/Single Ended
        - Two General Purpose Clock Output LVDS Pairs/Single Ended
        - FPGA IOs & General Purpose Clocks – Bank3C
        - Up to 24 LVDS IOs
        - Two General Purpose Clock Input LVDS Pairs/Single Ended
        - Two General Purpose Clock Output LVDS Pairs/Single Ended
        - JTAG Interface

- Power Supply: 5V
- Form Factor: 95mm x 75mm
- REACH & RoHS Compliant

<br><br>

## [Analog Devices AD-FMCDAQ2-EBZ&trade; Evaluation Board](https://www.arrow.com/en/products/ad-fmcdaq2-ebz/analog-devices)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/FMCDAQ2.png" width="800" hspace="40"/>

The AD-FMCDAQ2-EBZ Evaluation Board contains the following.
- [AD9680](https://www.analog.com/en/products/ad9680.html) 2-channel 14-Bit 1.0GSPS JESD204B ADC
- [AD9144](https://www.analog.com/en/products/ad9144.html) 4-Channel 16-Bit 2.8GSPS JESD204B DAC
- [AD9523-1](https://www.analog.com/en/products/ad9523-1.html) 14-Output 1GHz Clock Generator
    - 1 GHz for DAC sample rate
    - 1 GHz for ADC sample rate
    - 500 MHz for the reference clocks to the FPGA
- FPGA Mezzanine Card (FMC) High-Speed Connector
- [AD7291](https://www.analog.com/en/products/ad7291.html) 8-Channel 12-Bit ADC
- Miscellaneous Power and Timing components


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/FMCDAQ2_bd.png" width="600" hspace="40"/>


<br><br>
  
__[Return to FMCDAQ2 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-EBZ-Platform-User-Guide)__



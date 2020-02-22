
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/daq2_dk_CC_n.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/daq2_dk_bd_CC_n.png" width="900" hspace="40"/>

The AD-FMCDAQ2&trade; Platform uses 3 boards to implement a JESD204B interface between the IntelPSG Arria-10's&trade; HPS and the AD9144&trade; DAC and the AD9680&trade; ADC.

<br><br>

# Table of Contents

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle" />  [Arria10 SoC/FPGA FMC+ Development Platform](#arria10-soc/fpga-fmc+-development-platform)  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle" />  [iWave iW-RainboW-G24M&trade; SOM Board](#iw-rainbow-g24m-arria-10-som)  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png" valign="middle" />  [Analog Devices AD-FMCDAQ2-EBZ&trade; Evaluation Board](#analog-devices-ad-fmcdaq2-ebz-evaluation-board)  

  

<br><br>

## [Arria10 SoC/FPGA FMC Development Platform](https://www.arrow.com/en/products/iw-g24d-cu2f-4e002g-s008g-lcc/iwave-systems-technologies-pvt-ltd)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iWave Carrier Board_CC_n.png" width="800" hspace="40"/>

<br><br>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iWave-RainboW-G24D_CC_bd.png" width="800" hspace="40"/>


The iW-RainboW-G24D Arria 10SoC/FPGA Development Kit comprises of 2 boards, an [Arria 10 SoC/FPGA SOM](#iw-rainbow-g24m-Arria-10-som) and a custom carrier card. The SoM plugs into the carrier board via two 240-pin connectors.

The major components of the iWave Development Kit are identified by numbers:

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle" />  [iW-RainboW-G24M Arria 10 SOM](#iw-rainbow-g24m-arria-10-som)  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle" />  PCIe x4 Connector  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png" valign="middle" />  Gigabit Ethernet RJ45 (for HPS)  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png" valign="middle" />  USB Blaster II Connector  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle" />  DEBUG UART Connector  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_6.png" valign="middle" />  12VDC Power Input Jack  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_7.png" valign="middle" />  DEBUG Header  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_8.png" valign="middle" />  FMC (HPC) Connector  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_9.png" valign="middle" />  Up to 43 LVDS I/Os  


<br><br>

### [iW-RainboW-G24M Arria 10 SOM](https://www.iwavesystems.com/arria-10-soc-som.html).

The SOM is equipped with 32-bit DDR4 memory support for HPS with optional ECC and 64-bit DDR4 support for FPGA. The Arria 10 development kit carrier board supports required set of features like FMC (HPC) connector & PCIex4 connectors to validate Arria 10 SoC/FPGA high speed transceivers and other On-Board connectors to validate Arria10 SoC HPS interfaces.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iwave_som_CC_n.png" width="400" hspace="40"/>

<ul>
  <li><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_1.png" valign="middle" /> 
 <a href="https://www.intel.com/content/www/us/en/products/programmable/soc/arria-10.html">Intel Arria10 SoC/FPGA</a>
</li><ul>
    <li>Compatible Arria10 SoC Family - SX270, SX320, SX480, SX570, SX660 with up to 660K Logic Elements, 24 High-Speed Transceivers and integrated Dual-Core ARM Cortex A9 @ up to 1.5GHz/Core Hard Processor System (HPS).</li>
    <li>Compatible Arria10 FPGA Family - GX270, GX320, GX480, GX570, GX660, GX900, GX1150 with up to 1150K Logic Elements and 24 High-Speed transceivers</li></ul>  
  
    
<li><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_2.png" valign="middle" /> DDR4 RAM (64-bit) for FPGA (Optional)</li>  

<li><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_3.png" valign="middle" />  1GB DDR4 SDRAM (32-bit) for HPS (Expandable)</li>  

<li><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_4.png" valign="middle" /> 
 DDR4 SDRAM (8-bit) with ECC  for HPS (Expandable)</li>  

<li><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle" /> 
 MicroSD Connector for HPS booting </li>  

<li><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dot_5.png" valign="middle" /> 
 NAND Flash (on back side) for HPS booting (Optional) </li>  

<li> Configuration Flash for FPGA (Optional) </li></ul>  


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iwave_som_bd.png" width="600" hspace="40"/>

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

__[AD-FMCDAQ2-EBZ Clocking](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/daq2_clocking)__

<br><br>

__[Return to FMCDAQ2 Platform Architecture](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-Architecture)__

__[Return to FMCDAQ2 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-User-Guide)__



# Arrow High-Speed Converter Platforms featuring technology from Analog Devices and Intel

<p>
<a href="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/wiki_intro_9371.png" >
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/wiki_intro_9371.png" width="800" >
</a>
</p>

# Table of Contents
[Introduction](#introduction)\
[Platforms](#platforms)\
[JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework)\
[IIO Oscilloscope](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope)\
[IIO](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio)\
[LibIIO](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio)
<!--
[Terms of Use](#terms-of-use)
-->

## Introduction
Arrow High-Speed Converter Platforms include example designs for high performance Analog to Digital (ADC) and Digital to Analog (DAC) converters. Typical end user applications of this technology include Software Defined Radio and Radar.

These converters offer the flexibility of a selectable wideband frequency range. The converter hardware footprint is reduced by the utilization of the space-saving, high-speed JESD204B serial interface. These interfaces are typically comprised of multiple Giga-bit-per-second serial interfaces. Intel&reg; Arria&reg; 10 SoC FPGAs are well suited to interface to these converters and are featured prominently in these platforms. Intel SoC FPGAs include powerful Arm&reg; Cortex&reg;-A processors. 

Arrow Electronics&trade; has used production ready FPGA _System on Modules_ (SOM) in these platforms. They meet stringent industrial requirements and  can be used in end-user custom products. _SOMs_ reduce design complexity, enhance time to market, and in some cases, can lower total cost of ownership (_TCO_).

A platform is typically comprised of:
* SoC FPGA SOM
* Carrier card with FMC HPC connector
* Analog Devices FMC converter board

Example designs include:
* FPGA HDL code 
* Linux operating system
* Custom IIO Linux device drivers  
* IIO Oscilloscope, a Linux user space application 

Each platform is provided with a unique _Quick Start Guide_, ensuring a good out-of-box experience. Complete example design source code is provided in repositories. This includes sources for Linux and FPGA HDL code. 

All examples are based on original content provided by Analog Devices and Intel. 

## Platforms
The following platforms are available

* [ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)
* [ADRV9375 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-User-Guide)
* [AD-FMCDAQ2 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD-FMCDAQ2-Platform-User-Guide)
* [ADRV9009 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9009-Platform-User-Guide)
* [ADRV9002 Platform User Guide (Under Construction)](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-User-Guide)

<!--

* [ADRV9375 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-User-Guide)
* [ADRV9009 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9009-Platform-User-Guide)
## [IIO](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio)
## [IIO Oscilloscope](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope)
## Terms of Use
-->
  
#### [Next-JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework)
#### [Return to Table of Contents](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#table-of-contents)
#### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)
  
<br><br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

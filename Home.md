# Arrow High-Speed Converter Platforms featuring technology from Analog Devices & Intel PSG

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/wiki_intro.png" width="800" />

# Table of Contents
1. [Introduction](#introduction)
2. [Platforms](#platforms)
3. [IIO Oscilloscope](#iio-oscilloscope)
4. [IIO](#iio)
5. [LibIIO](#libiio)
6. [Terms of Use](#terms-of-use)

## Introduction
The Arrow High-Speed Converter Platforms provide example designs for high performance Analog to Digital and Digital to Analog converters. Typical applications include Software Defined Radio and Radar.

These converters offer the flexibility of a selectable wideband frequency range. The converter hardware footprint is reduced by the utilization of the space-saving, high-speed JESD204B serial interface. These interfaces are typically comprised of multiple RX / TX Gbps rate serial interfaces. Intel PSG SoC FPGAs are well suited to interface to these converters and are featured prominently in these platforms. The SoC FPGAs include powerful ARM Cortex-A processors. 

Custom device drivers run under Linux on the processors. User space applications, such as the IIO Oscilloscope, send data to and from the converters via Linux IIO custom device drivers. 

Arrow Electronics has used production ready FPGA System on Modules (SOM) in these platforms. They meet stringent industrial requirements and  can be used in end user custom products. SOMs reduce design complexity and enhance time to market.

Each platform is provided with a unique Quick Start Guide ensuring a good Out of Box experience. Complete example design source code is provided in repositories. This includes source for Linux and FPGA HDL code. 

All examples are based on original content provided by Analog Devices and Intel PSG. 

## Platforms
The following platforms are available

* [ADRV9371 / Critical Link Arria 10 SoC mitySOM](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371---Critical-Link-Arria-10-SoC-mitySOM)
* [ADRV9375 / Critical Link Arria 10 SoC mitySOM](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375---Critical-Link-Arria-10-SoC-mitySOM)
* [ADRV9009 / Critical Link Arria 10 SoC mitySOM](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9009---Critical-Link-Arria-10-SoC-mitySOM)



## IIO Oscilloscope
## IIO
## LibIIO
## Terms of Use
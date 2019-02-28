## Software architecture

### Introduction

The MitySOM-A10S&trade; SoC FPGA module has dual core Cortex-A9&trade; processors that delivers 5000 DMIPS of performance.
The ADRV9371 reference platform runs embedded linux on this platform. linux provides a rich set of infrastructure for netorking, file access and system management. In addition it is a widely supported platform and grants the developer access to a library of system services and existing applications.

User space applications, typically do not directly access hardware. This is done via system calls to drivers running in kernel space. The Industrial Input/Output (IIO) framework is used to support access to ADC and DAC devices from within a linux user space application. Analog Devices Inc. has created IIO device drivers to support many of their devices including the AD9371. 

## The Linux IIO framework 

The reader is encouraged to view the following [presentation]. It provides an overview of the IIO framework. An associated [video] can be viewed for more detail and a deeper understanding.

A typical Linux User Space application will utilize the Libiio API calls to access the kernel space IIO drivers. [Example] code is included in the Linux repository. It demonstrates how to configure the AD9371 and to transfer data to and from the device with the use of buffers.

## 



9371 Example

Bare Metal Application

system boot time discovery

linux boot with device tree
loaded drivers
spi discovery  
kernel space iio population

user space app access

libiio -- > iio api

  

<br>  
  

[**Return to Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Architecture)

[presentation]: https://archive.fosdem.org/2015/schedule/event/iiosdr/attachments/slides/708/export/events/attachments/iiosdr/slides/708/fosdem_2015_iio_sdr.pdf

[video]: http://ftp.fau.de/fosdem/2015/devroom-software_defined_radio/iiosdr.mp4

[Example]: https://github.com/analogdevicesinc/libiio/tree/master/examples


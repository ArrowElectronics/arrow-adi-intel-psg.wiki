## JESD204B Interface Framework

### FPGA HDL Support

The JESD204B standard defines multiple layers, each layer being responsible for a particular function. The Analog Devices JESD204B HDL solution follows the standard here and defines 4 layers. Physical layer, link layer, transport layer and application layer. For the first three layers Analog Devices provides standard components that can be linked up to provide a full JESD204B protocol processing chain.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_layers.png" />

Depending on the FPGA and converter combinations that are being interfaced different components can be chosen for the physical and transport layer. The FPGA defines which physical layer component should be used and the interfaced converter defines which transport layer component should be used.

The link layer component is selected based on the direction of the JESD204B link.

The application layer is user defined and can be used to implement application specific signal processing.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_chain.png" width = "600" />

#### Physical Layer

Physical layer peripherals are responsible for interfacing and configuring the high-speed serial transceivers.

- [AXI_ADXCVR](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_adxcvr): JESD204B Gigabit Transceiver Register Configuration Peripheral

- [UTIL_ADXCVR](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/util_adxcvr): JESD204B Gigabit Transceiver Interface Peripheral for Intel PSG FPGAs

#### Link Layer

Link layer peripherals are responsible for JESD204B protocol handling, including scrambling/descrambling, lane alignment, character replacement and alignment monitoring.

  * [JESD204B Transmit Peripheral](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_tx): JESD204B Link Layer Transmit Peripheral
  * [JESD204B Receive Peripheral](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_rx): JESD204B Link Layer Receive Peripheral

#### Transport Layer

Transport layer peripherals are responsible for converter specific data framing and de-framing.

  * [[resources:fpga:peripherals:jesd204:jesd204_tpl_adc|ADC JESD204B Transport Peripheral]] : JESD204B Transport Layer Receive Peripheral 
  * [[resources:fpga:peripherals:jesd204:jesd204_tpl_dac|DAC JESD204B Transport Peripheral]] : JESD204B Transport Layer Transmit Peripheral 




__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

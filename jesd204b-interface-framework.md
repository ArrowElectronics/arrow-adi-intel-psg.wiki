## JESD204B Interface Framework

The JESD204, JESD204A and the JESD204B data converter serial interface standard was created through the JEDEC committee to standardize and reduce the number of data inputs/outputs between high-speed data converters and other devices, such as FPGAs (field-programmable gate arrays). Fewer interconnects simplifies layout and allows smaller form factor realization without impacting overall system performance. These attributes are important to address the system size and cost constraints of a range of high speed ADC applications, including wireless infrastructure (GSM, EDGE, W-CDMA, LTE, CDMA2000, WiMAX, TD-SCDMA) transceiver architectures, software-defined radios, portable instrumentation, medical ultrasound equipment, and Mil/Aero applications such as radar and secure communications. Analog Devices is an original participating member of the JEDEC JESD204 standards committee and we have concurrently developed compliant data converter technology and tools, and a comprehensive product roadmap to fully enable our customers to take advantage of this significant interfacing breakthrough.

Analog Devices supplies a full-stack supporting JESD204B which provides a fully integrated system level experience. This solution includes

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3

  * [[#jesd204b_rapid_prototyping_platforms|Reference hardware platforms]] for rapid-prototyping
  * [FPGA HDL](#fpga-hdl-support) for interfacing JESD204B ADCs, DACs, and RF Transceivers 
  * [[#software_support|Software]] to configure the converter devices and FPGA HDL peripherals 

### How to Obtain a License

When customers and partners download software from github, or e-mail downloaded software to someone, they are obligated to comply to the terms and conditions of the [Software License Agreement](https://github.com/analogdevicesinc/hdl/blob/dev/library/jesd204/README.md). The core is released under two difference licenses. You may choose either:
  * Commercial licenses may be purchased from Analog Devices, Inc. or any authorized distributor by ordering [AD-IP-JESD204](https://www.analog.com/en/design-center/evaluation-hardware-and-software/jesd204-interface-framework.html). This will allow you to use the core in a closed system.
  * GPL 2, this allows you to use the core for any purpose, but you must release anything else that links to the JESD204 core (this would normally be your algorithmic IP). You do not need to sign anything purchase anything to use the JESD204 core under the GPL license.

There is only one core, the only difference is the license and support. If you have a question about the license: you can email jesd204-licensing@analog.com.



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

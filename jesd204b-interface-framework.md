# JESD204B Interface Framework

The JESD204, JESD204A and the JESD204B data converter serial interface standard was created through the JEDEC committee to standardize and reduce the number of data inputs/outputs between high-speed data converters and other devices, such as FPGAs (field-programmable gate arrays). Fewer interconnects simplifies layout and allows smaller form factor realization without impacting overall system performance. These attributes are important to address the system size and cost constraints of a range of high speed ADC applications, including wireless infrastructure (GSM, EDGE, W-CDMA, LTE, CDMA2000, WiMAX, TD-SCDMA) transceiver architectures, software-defined radios, portable instrumentation, medical ultrasound equipment, and Mil/Aero applications such as radar and secure communications. Analog Devices is an original participating member of the JEDEC JESD204 standards committee and we have concurrently developed compliant data converter technology and tools, and a comprehensive product roadmap to fully enable our customers to take advantage of this significant interfacing breakthrough.

Analog Devices supplies a full-stack supporting JESD204B which provides a fully integrated system level experience. This solution includes

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3

  * [[#jesd204b_rapid_prototyping_platforms|Reference hardware platforms]] for rapid-prototyping
  * [FPGA HDL](#fpga-hdl-support) for interfacing JESD204B ADCs, DACs, and RF Transceivers 
  * [[#software_support|Software]] to configure the converter devices and FPGA HDL peripherals 

## How to Obtain a License

When customers and partners download software from github, or e-mail downloaded software to someone, they are obligated to comply to the terms and conditions of the [Software License Agreement](https://github.com/analogdevicesinc/hdl/blob/dev/library/jesd204/README.md). The core is released under two difference licenses. You may choose either:
  * Commercial licenses may be purchased from Analog Devices, Inc. or any authorized distributor by ordering [AD-IP-JESD204](https://www.analog.com/en/design-center/evaluation-hardware-and-software/jesd204-interface-framework.html). This will allow you to use the core in a closed system.
  * GPL 2, this allows you to use the core for any purpose, but you must release anything else that links to the JESD204 core (this would normally be your algorithmic IP). You do not need to sign anything purchase anything to use the JESD204 core under the GPL license.

There is only one core, the only difference is the license and support. If you have a question about the license: you can email jesd204-licensing@analog.com.



## FPGA HDL Support

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_layers.png" align="right" />

The JESD204B standard defines multiple layers, each layer being responsible for a particular function. The Analog Devices JESD204B HDL solution follows the standard here and defines 4 layers. Physical layer, link layer, transport layer and application layer. For the first three layers Analog Devices provides standard components that can be linked up to provide a full JESD204B protocol processing chain.

Depending on the FPGA and converter combinations that are being interfaced different components can be chosen for the physical and transport layer. The FPGA defines which physical layer component should be used and the interfaced converter defines which transport layer component should be used.

The link layer component is selected based on the direction of the JESD204B link.

The application layer is user defined and can be used to implement application specific signal processing.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_chain.png" width = "600" align="center" />

### Physical Layer

Physical layer peripherals are responsible for interfacing and configuring the high-speed serial transceivers.

- [AXI_ADXCVR](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_adxcvr): JESD204B Gigabit Transceiver Register Configuration Peripheral

- [UTIL_ADXCVR](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/util_adxcvr): JESD204B Gigabit Transceiver Interface Peripheral for Intel PSG FPGAs

### Link Layer

Link layer peripherals are responsible for JESD204B protocol handling, including scrambling/descrambling, lane alignment, character replacement and alignment monitoring.

  * [JESD204B Transmit Peripheral](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_tx): JESD204B Link Layer Transmit Peripheral
  * [JESD204B Receive Peripheral](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_rx): JESD204B Link Layer Receive Peripheral

### Transport Layer

Transport layer peripherals are responsible for converter specific data framing and de-framing.

  * [[resources:fpga:peripherals:jesd204:jesd204_tpl_adc|ADC JESD204B Transport Peripheral]] : JESD204B Transport Layer Receive Peripheral 
  * [[resources:fpga:peripherals:jesd204:jesd204_tpl_dac|DAC JESD204B Transport Peripheral]] : JESD204B Transport Layer Transmit Peripheral 



==== Interfaces ====

Interfaces are a well-defined collection of wires that are used to communicate between components. The following interfaces are used to connect components of the HDL JESD204B processing stack.
===== Software Support =====

==== Linux ====

  * [[resources:tools-software:linux-drivers:jesd204:axi_jesd204_tx|JESD204B Transmit Linux Driver]]: Linux driver for the JESD204B transmit core.
  * [[resources:tools-software:linux-drivers:jesd204:axi_jesd204_rx|JESD204B Receive Linux Driver]]: Linux driver for the JESD204B receive core.
  * [[resources:tools-software:linux-software:jesd_eye_scan|JESD204B Statistical Eyescan Application]]

==== No-OS ====

===== Tutorial =====

  - [[.:jesd204:tutorial:introduction|Introduction]] 
  - [[.:jesd204:tutorial:system_architecture|System Architecture]] 
  - [[.:jesd204:tutorial:hdl_xilinx|HDL Xilinx]]
  - [[.:jesd204:tutorial:hdl_altera|HDL Altera]] 
  - [[.:jesd204:tutorial:linux|Linux]] 

===== Example Projects =====

  * [[:resources:fpga:xilinx:fmc:ad-fmcjesdadc1-ebz|AD-FMCJESDADC1-EBZ HDL Reference Design]]
    * [[https://github.com/analogdevicesinc/hdl/tree/hdl_2017_r1/projects/fmcjesdadc1/a10gx| Intel A10GX]] 
    * [[https://github.com/analogdevicesinc/hdl/tree/hdl_2017_r1/projects/fmcjesdadc1/a10soc| Intel A10SOC]] 
  * [[:resources:eval:user-guides:ad-fmcdaq2-ebz:reference_hdl|AD-FMCDAQ2-EBZ HDL Reference Design]]
    * [[https://github.com/analogdevicesinc/hdl/tree/hdl_2017_r1/projects/daq2/a10gx | Intel A10GX]]
    * [[https://github.com/analogdevicesinc/hdl/tree/hdl_2017_r1/projects/daq2/a10soc | Intel A10SOC]]
  * [[:resources:eval:user-guides:mykonos:reference_hdl|ADRV9371 HDL Reference Design]]
    * [[https://github.com/analogdevicesinc/hdl/tree/hdl_2017_r1/projects/adrv9371x/a10gx| Intel A10GX]]
    * [[https://github.com/analogdevicesinc/hdl/tree/hdl_2017_r1/projects/adrv9371x/a10soc| Intel A10SOC]]

===== Additional Information =====

  * [JESD204B Glossary](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary)

==== Technical Articles ====

  * [[http://www.analog.com/media/en/technical-documentation/technical-articles/JESD204B-Survival-Guide.pdf|JESD204B Survival Guide]]
  * [[http://www.analog.com/media/en/technical-documentation/technical-articles/Synchronizing-Sample-Clocks-of-a-Data-Converter-Array-Web.pdf|Synchronizing Sample Clocks of a Data Converter Array]]
==== JESD204B Rapid Prototyping Platforms ====

  * [[adi>EVAL-ADRV9371|ADRV9371]] ([[:resources:eval:user-guides:mykonos|User Guide]])
  * [[adi>EVAL-ADRV9008-9009|ADRV9009]] ([[:resources:eval:user-guides:adrv9009|User Guide]])
  * [[adi>AD-FMCJESDADC1-EBZ|AD-FMCJESDADC1-EBZ]]
  * [[adi>AD-FMCADC2-EBZ|AD-FMCADC2-EBZ]]
  * [[adi>EVAL-AD-FMCADC3-EBZ|AD-FMCADC3-EBZ]]
  * [[adi>EVAL-AD-FMCADC4-EBZ|AD-FMCADC4-EBZ]]
  * [[adi>AD-FMCDAQ2-EBZ|AD-FMCDAQ2-EBZ]] ([[:resources:eval:user-guides:ad-fmcdaq2-ebz|User Guide]])

==== JESD204B Analog-to-Digital Converters ====

  * [[adi>AD6673]]: 80 MHz Bandwidth, Dual IF Receiver
  * [[adi>AD6674]]: 385 MHz BW IF Diversity Receiver
  * [[adi>AD6676]]: Wideband IF Receiver Subsystem
  * [[adi>AD6677]]: 80 MHz Bandwidth, IF Receiver
  * [[adi>AD6684]]: 135 MHz Quad IF Receiver
  * [[adi>AD6688]]: RF Diversity and 1.2GHz BW Observation Receiver
  * [[adi>AD9208]]: 14-Bit, 3GSPS, JESD204B, Dual Analog-to-Digital Converter
  * [[adi>AD9234]]: 12-Bit, 1 GSPS/500 MSPS JESD204B, Dual Analog-to-Digital Converter
  * [[adi>AD9250]]: 14-Bit, 170 MSPS/250 MSPS, JESD204B, Dual Analog-to-Digital Converter
  * [[adi>AD9625]]: 12-Bit, 2.6 GSPS/2.5 GSPS/2.0 GSPS, 1.3 V/2.5 V Analog-to-Digital Converter
  * [[adi>AD9656]]: Quad, 16-Bit, 125 MSPS JESD204B 1.8 V Analog-to-Digital Converter
  * [[adi>AD9680]]: 14-Bit, 1.25 GSPS/1 GSPS/820 MSPS/500 MSPS JESD204B, Dual Analog-to-Digital Converter
  * [[adi>AD9683]]: 14-Bit, 170 MSPS/250 MSPS, JESD204B, Analog-to-Digital Converter
  * [[adi>AD9690]]: 14-Bit, 500 MSPS / 1 GSPS JESD204B, Analog-to-Digital Converter
  * [[adi>AD9691]]: 14-Bit, 1.25 GSPS JESD204B, Dual Analog-to-Digital Converter
  * [[adi>AD9694]]: 14-Bit, 500 MSPS JESD204B, Quad Analog-to-Digital Converter

==== JESD204B Digital-to-Analog Converters ====

  * [[adi>AD9135]]: Dual, 11-Bit, high dynamic, 2.8 GSPS, TxDAC+® Digital-to-Analog Converter
  * [[adi>AD9136]]: Dual, 16-Bit, 2.8 GSPS, TxDAC+® Digital-to-Analog Converter
  * [[adi>AD9144]]: Quad, 16-Bit, 2.8 GSPS, TxDAC+® Digital-to-Analog Converter
  * [[adi>AD9152]]: Dual, 16-Bit, 2.25 GSPS, TxDAC+ Digital-to-Analog Converter
  * [[adi>AD9154]]: Quad, 16-Bit, 2.4 GSPS, TxDAC+® Digital-to-Analog Converter
  * [[adi>AD9161]]: 11-Bit, 12 GSPS, RF Digital-to-Analog Converter
  * [[adi>AD9162]]: 16-Bit, 12 GSPS, RF Digital-to-Analog Converter
  * [[adi>AD9163]]: 16-Bit, 12 GSPS, RF DAC and Digital Upconverter
  * [[adi>AD9164]]: 16-Bit, 12 GSPS, RF DAC and Direct Digital Synthesizer
  * [[adi>AD9172]]: Dual, 16-Bit, 12 GSPS RF DAC with Channelizers

==== JESD204B RF Transceivers ====

  * [[adi>AD9371]]: SDR Integrated, Dual RF Transceiver with Observation Path
  * [[adi>ADRV9009]]: SDR Integrated, Dual RF Transceiver with Observation Path

==== JESD204B Clocking Solutions ====

  * [[adi>AD9528]]: JESD204B Clock Generator with 14 LVDS/HSTL Outputs
  * [[adi>HMC7043]]: High Performance, 3.2 GHz, 14-Output Fanout Buffer
  * [[adi>HMC7044]]: High Performance, 3.2 GHz, 14-Output Jitter Attenuator with JESD204B


__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

# ADC JESD204B Transport Peripheral

The ADC JESD204B Transport Peripheral implements the transport level handling of a JESD204B transmitter device. It is compatible with a [[#supported_devices|wide range of Analog Devices high-speed analog-to-digital converters]].

The core handles the JESD204B de-framing of the payload data.

The peripheral can be configured at runtime through a AXI4-Lite memory mapped register map.

## Features

  * ADI high-speed ADC compatible JESD204B data de-framing
  * Test-pattern checker
  * Per-channel data formating (sign-extension, two's complement to offset binary)
  * Runtime re-configurability through memory-mapped register interface (AXI4-Lite)

| Name | Description | Default |
| --- | --- | --- |
| ___ID___ | Instance identification number. | 0 |
| ___NUM_LANES___ | Number of lanes supported by the peripheral.\\ Equivalent to JESD204 ___L___ parameter. | 4 |
| ___NUM_CHANNELS___ | Number of converters supported by the peripheral.\\ Equivalent to JESD204 ___M___ parameter.| 2 |
| ___SAMPLES_PER_FRAME___ | Number of samples per frame.\\ Equivalent to JESD204 ___S___ parameter.  | 1 |
| ___CONVERTER_RESOLUTION___ | Resolution of the converter.\\ Equivalent to JESD204 ___N___ parameter.  | 16 |
| ___BITS_PER_SAMPLE___ | Number of bits per sample.\\ Equivalent to JESD204 ___NP___ parameter.  | 16 |
| ___OCTETS_PER_BEAT___ | Number of bytes per beat for each link.  | 4 |

## Signal and Interface Pins

| Name | Type | Description |
| --- | --- | --- |
| ___s_axi_aclk___ | Clock | All ___S_AXI___ signals are synchronous to this clock. |
| ___s_axi_aresetn___ | Synchronous active low reset | Resets the internal state of the peripheral. |
| ___S_AXI___ | AXI4-Lite bus slave | Memory mapped AXI-lite bus that provides access to modules register map. |
 __Link layer interface__
| ___link_clk___ | Clock | [[:resources:fpga:peripherals:jesd204:jesd204_glossary#clocks|Device clock]] for the JESD204B interface. Must be line clock / 40 for correct operation. |
| ___LINK_DATA___ | AXI4-Streaming interface slave | JESD204 link data interface. |
__Application layer interface__
| ___enable___ | Output | Channel enable indicator. |
| ___adc_valid___ | Output | Qualifier signal for each channel.  Always '1'. |
| ___adc_data___ | Output | Raw application layer data, every channel concatenated.  |
| ___adc_dovf___ | Input  | Application layer overflow. |

The S_AXI interface is synchronous to the s_axi_aclk clock. All other signals and interfaces are synchronous to the device_clk clock.

## Register Map

The register map of the core contains instances of several generic register maps like ADC common, ADC channel, DAC common, DAC channel etc. The following table presents the base addresses of each instance, after that can be found the detailed description of each generic register map. The absolute address of a register should be calculated by adding the instance base address to the registers relative address.

### Register Map base addresses
|Address | |Name | | |Description |
| --- | --- | --- | --- | --- | --- |
|DWORD |BYTE |  |  |  |  |
|__0x0000__ |__0x0000__ |__BASE__ | | | __See the [Base (common to all cores)](#base-common-to-all-cores) table for more detail__ |
|__0x0010__ |__0x0040__ |__ADC COMMON__ | | | __See the [ADC Common](#adc-common-axi_ad) table for more detail__ |
|__0x0080__ |__0x0200__ |__ADC TPL__ | | | __See the [JESD TPL](#jesd-tpl-up_tpl_common) table for more detail__ |
|__0x0100__ |__0x0400__ |__ADC CHANNELS__ | | | __See the [ADC Channel](#adc-channel-axi_ad) table for more detail__ |

#### Base (common to all cores)

|Address | Bits | Name | Type | Default	| Description|
| --- | --- | --- | --- | --- | --- |
|DWORD	BYTE
|__0x0000__	|__0x0000__	|__REG_VERSION__	| | |__Version and Scratch Registers__|
||[31:0]	|VERSION[31:0]	|RO	|0x00000000	|Version number. Unique to all cores.|
|__0x0001__	|__0x0004__	|__REG_ID__	| | |__Version and Scratch Registers__|
||[31:0]	|ID[31:0]	|RO	|0x00000000	|Instance identifier number.|
|__0x0002__	|__0x0008__	|__REG_SCRATCH__	| | |__Version and Scratch Registers__|
||[31:0]	|SCRATCH[31:0]	|RW	|0x00000000	|Scratch register.|
|__0x0003__	|__0x000c__	|__REG_CONFIG__	| | |__Version and Scratch Registers__|
||[0]	|IQCORRECTION_DISABLE	|RO	|0x0	|If set, indicates that the IQ Correction module was not implemented. (as a result of a configuration of the IP instance)|
||[1]	|DCFILTER_DISABLE	|RO	|0x0	|If set, indicates that the DC Filter module was not implemented. (as a result of a configuration of the IP instance)|
||[2]	|DATAFORMAT_DISABLE	|RO	|0x0	|If set, indicates that the Data Format module was not implemented. (as a result of a configuration of the IP instance)|
||[3]	|USERPORTS_DISABLE	|RO	|0x0	|If set, indicates that the logic related to the User Data Format (e.g. decimation) was not implemented. (as a result of a configuration of the IP instance)|
||[4]	|MODE_1R1T	|RO	|0x0	|If set, indicates that the core was implemented in 1 channel mode. (e.g. refer to AD9361 data sheet)|
||[5]	|DELAY_CONTROL_DISABLE	|RO	|0x0	|If set, indicates that the delay control is disabled for this IP. (as a result of a configuration of the IP instance)|
||[6]	|DDS_DISABLE	|RO	|0x0	|If set, indicates that the DDS is disabled for this IP. (as a result of a configuration of the IP instance)|
||[7]	|CMOS_OR_LVDS_N	|RO	|0x0	|CMOS or LVDS mode is used for the interface. (as a result of a configuration of the IP instance)|
||[8]	|PPS_RECEIVER_ENABLE	|RO	|0x0	|If set, indicates the PPS receiver is enabled. (as a result of a configuration of the IP instance)|
||[9]	|SCALECORRECTION_ONLY	|RO	|0x0	|If set, indicates that the IQ Correction module implements only scale correction. IQ correction must be enabled. (as a result of a configuration of the IP instance)|
|__0x0004__	|__0x0010__	|__REG_PPS_IRQ_MASK__	| | |__PPS Interrupt mask__|
||[0]	|PPS_IRQ_MASK|	RW	|0x1	|Mask bit for the 1PPS receiver interrupt|

#### ADC Common (axi_ad*)

#### JESD TPL (up_tpl_common)

#### ADC Channel (axi_ad*)


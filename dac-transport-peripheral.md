# DAC JESD204B Transport Peripheral

The DAC JESD204B Transport Peripheral (AD-IP-JESD204-TRANSPORT-DAC) implements the transport level handling of a JESD204B transmitter device. It is compatible with a [wide range of Analog Devices high-speed digital-to-analog converters](#supported-devices).

The core handles the JESD204B framing of the user-provided payload data. In addition it is capable of generating standard and user-defined test-pattern data for interface verification. It also features a per-channel dual-tone DDS that can be used to dynamically generate test-tones.

The peripheral can be configured at runtime through a AXI4-Lite memory mapped register map.

## Features

  * ADI high-speed DAC compatible JESD204B data framing
  * Test-pattern generator for interface verification
  * Per-channel dual-tone DDS (optional)
  * Runtime re-configurability through memory-mapped register interface (AXI4-Lite)

## Block Diagram

<p align="center"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ad_ip_jesd204_transport_dac.png" width="800" ></p>

## Synthesis Configuration Parameters

| Name | Description | Default |
| --- | --- |:---:|
| ___ID___ | Instance identification number. | 0 |
| ____NUM_LANES____ | Number of lanes supported by the peripheral.<br /> Equivalent to JESD204 __L__ parameter. | 4 |
| ____NUM_CHANNELS____ | Number of converters supported by the peripheral.<br /> Equivalent to JESD204 __M__ parameter.| 2 |
| ____SAMPLES_PER_FRAME____ | Number of samples per frame.<br /> Equivalent to JESD204 __S__ parameter.  | 1 |
| ____CONVERTER_RESOLUTION____ | Resolution of the converter.<br /> Equivalent to JESD204 __N__ parameter.  | 16 |
| ____BITS_PER_SAMPLE____ | Number of bits per sample.<br /> Equivalent to JESD204 __NP__ parameter.  | 16 |
| ____OCTETS_PER_BEAT____ | Number of bytes per beat for each link.  | 4 |
| ____DDS_TYPE____ | DDS Type. Set 1 for CORDIC or 2 for Polynomial | 1 |
| ____DDS_CORDIC_DW____ | CORDIC DDS Data Width | 16 |
| ____DDS_CORDIC_PHASE_DW____ | CORDIC DDS Phase Width | 16 |
| ____DATAPATH_DISABLE____ | Disable instantiation of DDS core. | 0 |

## Signal and Interface Pins

| Name | Type | Description |
| --- | --- | --- |
| Configuration interface | | |
| ___s_axi_aclk___    | Clock                        | All __S_AXI__ signals and __irq__ are synchronous to this clock. |
| ___s_axi_aresetn___ | Synchronous active low reset | Resets the internal state of the peripheral. |
| ___S_AXI___         | AXI4-Lite bus slave          | Memory mapped AXI-lite bus that provides access to modules register map. |
| Link layer interface | | |
| ___link_clk___  | Clock | [Device clock](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki//jesd204_glossary#clocks) for the JESD204B interface. Must be line clock / 40 for correct operation. |
| ___LINK_DATA___ | AXI4-Streaming interface | Framed transmit data towards link layer. |
| Application layer interface | | |
| ___enable___    | Output | Request signal for each channel. |
| ___dac_valid___ | Output | Qualifier signal for each channel.  Always '1'. |
| ___dac_ddata___ | Input  | Raw application layer data, every channel concatenated.  |
| ___dac_dunf___ | Input  | Application layer underflow. |


## Register Map

The register map of the core contains instances of several generic register maps like ADC common, ADC channel, DAC common, DAC channel etc. The following table presents the base addresses of each instance, after that can be found the detailed description of each generic register map. The absolute address of a register should be calculated by adding the instance base address to the registers relative address.

### Register Map base addresses

|Address ||Name |Description |
| --- | --- | --- | --- |
|DWORD |BYTE |  |  |
|__0x0000__ |__0x0000__ |__BASE__ | __See the [Base (common to all cores)](#base-common-to-all-cores) table for more detail__ |
|__0x0010__ |__0x0040__ |__DAC COMMON__ | __See the [DAC Common](#base-dac-common-axi_ad) table for more detail__ |
|__0x0080__ |__0x0200__ |__DAC TPL__ | __See the [JESD TPL](#jesd-tpl-up_tpl_common) table for more detail__ |
|__0x0100__ |__0x0400__ |__DAC CHANNELS__ | __See the [DAC Channel](#dac-channel-axi_ad) table for more detail__ |

#### Base (common to all cores)

#### DAC Common (axi_ad*)

#### JESD TPL (up_tpl_common)

#### DAC Channel (axi_ad*)

|Address|Bits|Name|Type|Default|Description|
| --- | --- | --- | --- | --- | --- |
|DWORD|BYTE|
|__0x0000__|__0x0000__|__REG_CHAN_CNTRL_1__|||__DAC Channel Control & Status (channel - 0)__
||[15:0]|DDS_SCALE_1[15:0]|RW|0x0000|The DDS scale for tone 1. Defines the amplitude of the tone. The format is 1.1.14 fixed point (signed, integer, fractional). The DDS in general runs on 16-bits, note that if you do use both channels and set both scale to 0x4000, it is over-range. The final output is (channel_1_fullscale * scale_1) + (channel_2 * scale_2). NOT-APPLICABLE if DDS_DISABLE is set (0x1).
|__0x0001__|__0x0004__|__REG_CHAN_CNTRL_2__|||__DAC Channel Control & Status (channel - 0)__
||[31:16]|DDS_INIT_1[15:0]|RW|0x0000|The DDS phase initialization for tone 1. Defines the initial phase offset of the tone. NOT-APPLICABLE if DDS_DISABLE is set (0x1).
||[15:0]|DDS_INCR_1[15:0]|RW|0x0000|Defines the resolution of the phase accumulator. Its value can be defined by INCR = (f_out * 2^16) * clkratio / f_if; where f_out is the generated output frequency, and f_if is the frequency of the digital interface, and clock_ratio is the ratio between the sampling clock and the interface clock. NOT-APPLICABLE if DDS_DISABLE is set (0x1).
|__0x0002__|__0x0008__|__REG_CHAN_CNTRL_3__|||__DAC Channel Control & Status (channel - 0)__
||[15:0]|DDS_SCALE_2[15:0]|RW|0x0000|The DDS scale for tone 1. Defines the amplitude of the tone. The format is 1.1.14 fixed point (signed, integer, fractional). The DDS in general runs on 16-bits, note that if you do use both channels and set both scale to 0x4000, it is over-range. The final output is (channel_1_fullscale * scale_1) + (channel_2 * scale_2). NOT-APPLICABLE if DDS_DISABLE is set (0x1).
|__0x0003__|__0x000c__|__REG_CHAN_CNTRL_4__|||__DAC Channel Control & Status (channel - 0)__
||[31:16]|DDS_INIT_2[15:0]|RW|0x0000|The DDS phase initialization for tone 1. Defines the initial phase offset of the tone. NOT-APPLICABLE if DDS_DISABLE is set (0x1).
||[15:0]|DDS_INCR_2[15:0]|RW|0x0000|Defines the resolution of the phase accumulator. Its value can be defined by INCR = (f_out * 2^16) * clkratio / f_if; where f_out is the generated output frequency, and f_if is the frequency of the digital interface, and clock_ratio is the ratio between the sampling clock and the interface clock. NOT-APPLICABLE if DDS_DISABLE is set (0x1).
|__0x0004__|__0x0010__|__REG_CHAN_CNTRL_5__|||__DAC Channel Control & Status (channel - 0)__
||[31:16]|DDS_PATT_2[15:0]|RW|0x0000|The DDS data pattern for this channel.
||[15:0]|DDS_PATT_1[15:0]|RW|0x0000|The DDS data pattern for this channel.
|__0x0005__|__0x0014__|__REG_CHAN_CNTRL_6__|||__DAC Channel Control & Status (channel - 0)__
||[2]|IQCOR_ENB|RW|0x0|if set, enables IQ correction. NOT-APPLICABLE if DAC_DP_DISABLE is set (0x1).
||[1]|DAC_LB_OWR|RW|0x0|If set, forces DAC_DDS_SEL to 0x8, loopback If DAC_LB_OWR and DAC_PN_OWR are both set, they are ignored
||[0]|DAC_PN_OWR|RW|0x0|IF set, forces DAC_DDS_SEL to 0x09, device specific pnX If DAC_LB_OWR and DAC_PN_OWR are both set, they are ignored
|__0x0006__|__0x0018__|__REG_CHAN_CNTRL_7__|||__DAC Channel Control & Status (channel - 0)__
||[3:0]|DAC_DDS_SEL[3:0]|RW|0x00|Select internal data sources (available only if the DAC supports it). 0x00: internal tone (DDS) 0x01: pattern (SED) 0x02: input data (DMA) 0x03: 0x00 0x04: pn7 (standard O.150) 0x05: pn15 (standard O.150) 0x06: pn23 (standard O.150) 0x07: pn31 (standard O.150) 0x08: loopback data (ADC) 0x09: pnX (Device specific e.g. ad9361)
|__0x0007__|__0x001c__|__REG_CHAN_CNTRL_8__|||__DAC Channel Control & Status (channel - 0)__
||[31:16]|IQCOR_COEFF_1[15:0]|RW|0x0000|IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the scale value and the format is 1.1.14 (sign, integer and fractional bits). If matrix multiplication is used, this is the channel I coefficient and the format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).
||[15:0]|IQCOR_COEFF_2[15:0]|RW|0x0000|IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the offset value and the format is 2's complement. If matrix multiplication is used, this is the channel Q coefficient and the format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).
|__0x0008__|__0x0020__|__REG_USR_CNTRL_3__|||__DAC Channel Control & Status (channel - 0)__
||[25]|USR_DATATYPE_BE|RW|0x0|The user data type format- if set, indicates big endian (default is little endian). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
||[24]|USR_DATATYPE_SIGNED|RW|0x0|The user data type format- if set, indicates signed (2's complement) data (default is unsigned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
||[23:16]|USR_DATATYPE_SHIFT[7:0]|RW|0x00|The user data type format- the amount of right shift for actual samples within the total number of bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
||[15:8]|USR_DATATYPE_TOTAL_BITS[7:0]|RW|0x00|The user data type format- number of total bits used for a sample. The total number of bits must be an integer multiple of 8 (byte aligned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
||[7:0]|USR_DATATYPE_BITS[7:0]|RW|0x00|The user data type format- number of bits in a sample. This indicates the actual sample data bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
|__0x0009__|__0x0024__|__REG_USR_CNTRL_4__|||__DAC Channel Control & Status (channel - 0)__
||[31:16]|USR_INTERPOLATION_M[15:0]|RW|0x0000|This holds the user interpolation M value of the channel that is currently being selected on the multiplexer above. The total interpolation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
||[15:0]|USR_INTERPOLATION_N[15:0]|RW|0x0000|This holds the user interpolation N value of the channel that is currently being selected on the multiplexer above. The total interpolation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
|__0x000A__|__0x0028__|__REG_USR_CNTRL_5__|||__DAC Channel Control & Status (channel - 0)__
||[1:0]|DAC_IQ_MODE[1:0]|RW|0x0|Allows IQ swap
|__0x0010__|__0x0040__|__REG\_\*__ |||__Channel 1, similar to registers 0x100 to 0x10f.__
|__0x0020__|__0x0080__|__REG\_\*__ |||__Channel 2, similar to registers 0x100 to 0x10f.__
|__0x00F0__|__0x03c0__| __REG\_\*__ |||__Channel 15, similar to registers 0x100 to 0x10f.__

## Theory of Operation

### Data paths

The data is intended for the DAC can have multiple sources:
  * __DMA source__ Raw data can be accepted from a external block representing the Application layer. 
  * __DDS source__ For each DAC channel a dual-tone can be generated by a DDS core.
  * __PRBS source__ For each DAC channel one of the following PN sequence can be selected: PN7, PN15, inverted PN7, inverted PN15

### Interfaces and Signals

#### Application layer interface

The application layer connects to the framer block when the DMA source is selected. The framer module takes sample data and maps it onto the format that the JESD204 link expects for the specified framer configuration.

The data in the application layer interface __dac_ddata__ is expected to have the following layout:

     MSB                                                                  LSB
    [ MmSn, ..., MmS1, MnS0, ..., M1Sn, ... M1S1, M1S0, M0Sn, ... M0S1, M0S0 ] 
 
Where MjSi refers to the i-th sample of the j-th converter. With m being the number of converters and n the number 
of samples per converter per beat.

The core asserts the __enable__ signal for each channel that is enabled by the software. The __dac_ddata__ data bus must contain data for each channel regardless if the channels are enabled or not.

#### Link layer interface

The link layer interface description can be found in the [User Data Interface](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_tx#user-data-interface-tx_data) section of the [JESD204B Link Transmit Peripheral](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_tx) IP.

#### Clock Monitor

The __REG_STATUS__ (__0x054__) register __CLK_FREQ__ field allows to determine the clock rate of the device clock (__link_clk__) relative to the AXI interface clock (__s_axi_aclk__). This can be used to verify that the device clock is running at the expected rate. 

The number is represented as unsigned 16.16 format. Assuming a 100MHz processor clock this corresponds to a resolution of 1.523kHz per LSB. A raw value of 0 indicates that the link clock is currently not active.


## Restrictions
Reduced number of octets-per-frame (__F__) settings. The following values are supported by the peripheral: 1, 2, 4 

## Software Support

<note important>To ensure correct operation it is highly recommended to use the Analog Devices provided JESD204B software packages for interfacing the peripheral. Analog Devices is not able to provide support in case issues arise from using custom low-level software for interfacing the peripheral.</note>

## Supported Devices

  * [AD9135](http://www.analog.com/AD9135)
  * [AD9136](http://www.analog.com/AD9136)
  * [AD9144](http://www.analog.com/AD9144)
  * [AD9152](http://www.analog.com/AD9152)
  * [AD9154](http://www.analog.com/AD9154)
  * [AD9161](http://www.analog.com/AD9161)
  * [AD9162](http://www.analog.com/AD9162)
  * [AD9163](http://www.analog.com/AD9163)
  * [AD9164](http://www.analog.com/AD9164)
  * [AD9172](http://www.analog.com/AD9172)
  * [AD9173](http://www.analog.com/AD9173)
  * [AD9174](http://www.analog.com/AD9174)
  * [AD9175](http://www.analog.com/AD9175)
  * [AD9176](http://www.analog.com/AD9176)

## Technical Support

Analog Devices will provide limited online support for anyone using the core with Analog Devices components (ADC, DAC, Video, Audio, etc) via the [[https://ez.analog.com/community/fpga|EngineerZone]].
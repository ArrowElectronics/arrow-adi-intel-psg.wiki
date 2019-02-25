# DAC JESD204B Transport Peripheral

The DAC JESD204B Transport Peripheral (AD-IP-JESD204-TRANSPORT-DAC) implements the transport level handling of a JESD204B transmitter device. It is compatible with a [wide range of Analog Devices high-speed digital-to-analog converters](#supported-devices).

The core handles the JESD204B framing of the user-provided payload data. In addition it is capable of generating standard and user-defined test-pattern data for interface verification. It also features a per-channel dual-tone DDS that can be used to dynamically generate test-tones.

The peripheral can be configured at runtime through a AXI4-Lite memory mapped register map.

## Features

  * ADI high-speed DAC compatible JESD204B data framing
  * Test-pattern generator for interface verification
  * Per-channel dual-tone DDS (optional)
  * Runtime re-configurability through memory-mapped register interface (AXI4-Lite)

## Files

[ad_ip_jesd204_tpl_dac.v](http://github.com/analogdevicesinc/hdl/blob/master/library/jesd204/ad_ip_jesd204_tpl_dac/ad_ip_jesd204_tpl_dac.v)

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

| Address | Bits | Name | Type | Default | Description |
| --- | --- | --- | --- | --- | --- |
| DWORD | BYTE |
| __0x0000__ | __0x0000__ | __REG_VERSION__ ||| __Version and Scratch Registers__
|| [31:0] | VERSION[31:0] | RO | 0x00000000 | Version number. Unique to all cores.
| __0x0001__ | __0x0004__ | __REG_ID__ ||| __Version and Scratch Registers__
|| [31:0] | ID[31:0] | RO | 0x00000000 | Instance identifier number.
| __0x0002__ | __0x0008__ | __REG_SCRATCH__ ||| __Version and Scratch Registers__
|| [31:0] | SCRATCH[31:0] | RW | 0x00000000 | Scratch register.
| __0x0003__ | __0x000c__ | __REG_CONFIG__ ||| __Version and Scratch Registers__
|| [0] | IQCORRECTION_DISABLE | RO | 0x0 | If set, indicates that the IQ Correction module was not implemented. (as a result of a configuration of the IP instance)
|| [1] | DCFILTER_DISABLE | RO | 0x0 | If set, indicates that the DC Filter module was not implemented. (as a result of a configuration of the IP instance)
|| [2] | DATAFORMAT_DISABLE | RO | 0x0 | If set, indicates that the Data Format module was not implemented. (as a result of a configuration of the IP instance)
|| [3] | USERPORTS_DISABLE | RO | 0x0 | If set, indicates that the logic related to the User Data Format (e.g. decimation) was not implemented. (as a result of a configuration of the IP instance)
|| [4] | MODE_1R1T | RO | 0x0 | If set, indicates that the core was implemented in 1 channel mode. (e.g. refer to AD9361 data sheet)
|| [5] | DELAY_CONTROL_DISABLE | RO | 0x0 | If set, indicates that the delay control is disabled for this IP. (as a result of a configuration of the IP instance)
|| [6] | DDS_DISABLE | RO | 0x0 | If set, indicates that the DDS is disabled for this IP. (as a result of a configuration of the IP instance)
|| [7] | CMOS_OR_LVDS_N | RO | 0x0 | CMOS or LVDS mode is used for the interface. (as a result of a configuration of the IP instance)
|| [8] | PPS_RECEIVER_ENABLE | RO | 0x0 | If set, indicates the PPS receiver is enabled. (as a result of a configuration of the IP instance)
|| [9] | SCALECORRECTION_ONLY | RO | 0x0 | If set, indicates that the IQ Correction module implements only scale correction. IQ correction must be enabled. (as a result of a configuration of the IP instance)
| __0x0004__ | __0x0010__ | __REG_PPS_IRQ_MASK__ ||| __PPS Interrupt mask__
|| [0] | PPS_IRQ_MASK | RW | 0x1 | Mask bit for the 1PPS receiver interrupt

#### DAC Common (axi_ad*)

| Address | Bits | Name | Type | Default | Description |
| --- | --- | --- | ---- | ---- | --- |
| DWORD | BYTE |
| __0x0010__ | __0x0040__ | __REG_RSTN__ ||| __DAC Interface Control & Status__
|| [2] | CE_N | RW | 0x0 | Clock enable, default is enabled(0x0). An inverse version of the signal is exported out of the module to control clock enables
|| [1] | MMCM_RSTN | RW | 0x0 | MMCM reset only (required for DRP access). Reset, default is IN-RESET (0x0), software must write 0x1 to bring up the core.
|| [0] | RSTN | RW | 0x0 | Reset, default is IN-RESET (0x0), software must write 0x1 to bring up the core.
| __0x0011__ | __0x0044__ | __REG_CNTRL_1__ ||| __DAC Interface Control & Status__
|| [0] | SYNC | RW | 0x0 | Setting this bit synchronizes channels within a DAC, and across multiple instances. This bit self clears.
| __0x0012__ | __0x0048__ | __REG_CNTRL_2__ ||| __DAC Interface Control & Status__
|| [7] | PAR_TYPE | RW | 0x0 | Select parity even (0x0) or odd (0x1).
|| [6] | PAR_ENB | RW | 0x0 | Select parity (0x1) or frame (0x0) mode.
|| [5] | R1_MODE | RW | 0x0 | Select number of RF channels 1 (0x1) or 2 (0x0).
|| [4] | DATA_FORMAT | RW | 0x0 | Select data format 2's complement (0x0) or offset binary (0x1). NOT-APPLICABLE if DAC_DP_DISABLE is set (0x1).
|| [3:0] | RESERVED[3:0] | NA | 0x00 | Reserved
| __0x0013__ | __0x004c__ | __REG_RATECNTRL__ ||| __DAC Interface Control & Status__
|| [7:0] | RATE[7:0] | RW | 0x00 | The effective dac rate (the maximum possible rate is dependent on the interface clock). The samples are generated at 1/RATE of the interface clock.
| __0x0014__ | __0x0050__ | __REG_FRAME__ ||| __DAC Interface Control & Status__
|| [0] | FRAME | RW | 0x0 | The use of frame is device specific. Usually setting this bit to 1 generates a FRAME (1 DCI clock period) pulse on the interface. This bit self clears.
| __0x0015__ | __0x0054__ | __REG_STATUS__ ||| __DAC Interface Control & Status__
|| [31:0] | CLK_FREQ[31:0] | RO | 0x00000000 | Interface clock frequency. This is relative to the processor clock and in many cases is 100MHz. The number is represented as unsigned 16.16 format. Assuming a 100MHz processor clock the minimum is 1.523kHz and maximum is 6.554THz. The actual interface clock is CLK_FREQ * CLK_RATIO (see below). Note that the actual sampling clock may not be the same as the interface clock- software must consider device specific implementation parameters to calculate the final sampling clock.
| __0x0016__ | __0x0058__ | __REG_STATUS__ ||| __DAC Interface Control & Status__
|| [31:0] | CLK_RATIO[31:0] | RO | 0x00000000 | Interface clock ratio - as a factor actual received clock. This is implementation specific and depends on any serial to parallel conversion and interface type (ddr/sdr/qdr).
| __0x0017__ | __0x005c__ | __REG_STATUS__ ||| __DAC Interface Control & Status__
|| [0] | STATUS | RO | 0x0 | Interface status, if set indicates no errors. If not set, there are errors, software may try resetting the cores.
| __0x0018__ | __0x0060__ | __REG_DAC_CLKSEL__ ||| __DAC Interface Control & Status__
|| [0] | DAC_CLKSEL | RW | 0x0 | Allows changing of the clock polarity. Note: its default value is CLK_EDGE_SEL
| __0x001C__ | __0x0070__ | __REG_DRP_CNTRL__ ||| __DRP Control & Status__
|| [28] | DRP_RWN | RW | 0x0 | DRP read (0x1) or write (0x0) select (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).
|| [27:16] | DRP_ADDRESS[11:0] | RW | 0x00 | DRP address, designs that contain more than one DRP accessible primitives have selects based on the most significant bits (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).
|| [15:0] | RESERVED[15:0] | RO | 0x0000 | Reserved for backwards compatibility
| __0x001D__ | __0x0074__ | __REG_DRP_STATUS__ ||| __DAC Interface Control & Status__
|| [17] | DRP_LOCKED | RO | 0x0 | If set indicates the MMCM/PLL is locked
|| [16] | DRP_STATUS | RO | 0x0 | If set indicates busy (access pending). The read data may not be valid if this bit is set (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).
|| [15:0] | RESERVED[15:0] | RO | 0x0000 | Reserved for backwards compatibility
| __0x001E__ | __0x0078__ | __REG_DRP_WDATA__ ||| __DAC Interface Control & Status__
|| [15:0] | DRP_WDATA[15:0] | RW | 0x0000 | DRP write data (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).
| __0x001F__ | __0x007c__ | __REG_DRP_RDATA__ ||| __DAC Interface Control & Status__
|| [15:0] | DRP_RDATA | RO | 0x0000 | DRP read data (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).
| __0x0022__ | __0x0088__ | __REG_UI_STATUS__ ||| __User Interface Status__
|| [1] | UI_OVF | RW1C | 0x0 | User Interface overflow. If set, indicates an overflow occurred during data transfer at the user interface (FIFO interface). Software must write a 0x1 to clear this register bit.
|| [0] | UI_UNF | RW1C | 0x0 | User Interface underflow. If set, indicates an underflow occurred during data transfer at the user interface (FIFO interface). Software must write a 0x1 to clear this register bit.
| __0x0028__ | __0x00a0__ | __REG_USR_CNTRL_1__ ||| __DAC User Control & Status__
|| [7:0] | USR_CHANMAX[7:0] | RW | 0x00 | This indicates the maximum number of inputs for the channel data multiplexers. User may add different processing modules as inputs to the dac. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
| __0x002E__ | __0x00b8__ | __REG_DAC_GPIO_IN__ ||| __DAC GPIO inputs__
|| [31:0] | DAC_GPIO_IN[31:0] | RO | 0x00000000 | This reads auxiliary GPI pins of the DAC core
| __0x002F__ | __0x00bc__ | __REG_DAC_GPIO_OUT__ ||| __DAC GPIO outputs__
|| [31:0] | DAC_GPIO_OUT[31:0] | RW | 0x00000000 | This controls auxiliary GPO pins of the DAC core NOT-APPLICABLE if GPIO_DISABLE is set (0x1).

#### JESD TPL (up_tpl_common)

| Address | Bits | Name | Type | Default | Description|
| --- | --- | --- | --- | --- | --- |
| DWORD | BYTE |
| __0x00000__ | __0x0000__ | __REG_TPL_CNTRL__ ||| __JESD, TPL Control__
|| [3:0] | PROFILE_SEL | RW | 0x00 | Selects one of the available deframer/framers from the transport layer. Valid only if PROFILE_NUM > 1.
| __0x00001__ | __0x0004__ | __REG_TPL_STATUS__ ||| __JESD, TPL Status__
|| [3:0] | PROFILE_NUM | RO | 0x00 | Number of supported framer/deframer profiles.
| __0x00010__ | __0x0040__ | __REG_TPL_DESCRIPTOR_1__ ||| __JESD, TPL descriptor for profile__
|| [7:0] | JESD_M | RO | 0x00 | Converter Count.
|| [15:8] | JESD_L | RO | 0x00 | Lane Count.
|| [23:16] | JESD_S | RO | 0x00 | Samples per Converter per Frame.
|| [7:0] | JESD_F | RO | 0x00 | Octets per Frame per Lane.
| __0x00011__ | __0x0044__ | __REG_TPL_DESCRIPTOR_2__ ||| __JESD, TPL descriptor for profile__
|| [7:0] | JESD_N | RO | 0x00 | Converter Resolution.
|| [15:8] | JESD_NP | RO | 0x00 | Total Number of Bits per Sample.
| __0x00012__ | __0x0048__ | __REG\_\*__ ||| __Profile 1, similar to registers 0x00010 to 0x00011.__
| __0x00014__ | __0x0050__ | __REG\_\*__ ||| __Profile 2, similar to registers 0x00010 to 0x00011.__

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

Analog Devices will provide limited online support for anyone using the core with Analog Devices components (ADC, DAC, Video, Audio, etc) via the [EngineerZone](https://ez.analog.com/community/fpga).

__[Return to JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework)__

__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

<br>  

|||
| --- | --- |
|Information from this site was obtained from |<a href="https://wiki.analog.com/resources/fpga/peripherals/jesd204/jesd204_tpl_dac"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/>|

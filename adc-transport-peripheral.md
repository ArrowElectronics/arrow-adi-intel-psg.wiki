# ADC JESD204B Transport Peripheral

The ADC JESD204B Transport Peripheral implements the transport level handling of a JESD204B transmitter device. It is compatible with a [wide range of Analog Devices high-speed analog-to-digital converters](#supported-devices).

The core handles the JESD204B de-framing of the payload data.

The peripheral can be configured at runtime through a AXI4-Lite memory mapped register map.

## Features

  * ADI high-speed ADC compatible JESD204B data de-framing
  * Test-pattern checker
  * Per-channel data formating (sign-extension, two's complement to offset binary)
  * Runtime re-configurability through memory-mapped register interface (AXI4-Lite)

## Files

[ad_ip_jesd204_tpl_adc.v](http://github.com/analogdevicesinc/hdl/blob//master/library/jesd204/ad_ip_jesd204_tpl_adc/ad_ip_jesd204_tpl_adc.v)

## Block Diagram

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ad_ip_jesd204_transport_adc.png" width="700" />

## Synthesis Configuration Parameters

| Name | Description | Default |
| --- | --- |:---:|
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
| ___link_clk___ | Clock | [Device clock](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#clocks) for the JESD204B interface. Must be line clock / 40 for correct operation. |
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

|Address|Bits|Name|Type|Default	|Description|
| --- | --- | --- | --- | --- | --- |
|DWORD	|BYTE|
|__0x0010__	|__0x0040__	|__REG_RSTN__	|||__ADC Interface Control & Status__|
||[2]	|CE_N	|RW	|0x0	|Clock enable, default is enabled(0x0). An inverse version of the signal is exported out of the module to control clock enables|
||[1]	|MMCM_RSTN	|RW	|0x0	|MMCM reset only (required for DRP access). Reset, default is IN-RESET (0x0), software must write 0x1 to bring up the core.|
||[0]	|RSTN	|RW	|0x0	|Reset, default is IN-RESET (0x0), software must write 0x1 to bring up the core.|
|__0x0011__	|__0x0044__	|__REG_CNTRL__	|||__ADC Interface Control & Status__|
||[3]	|SYNC	|RW	|0x0	|Initialize synchronization between multiple ADCs|
||[2]	|R1_MODE	|RW	|0x0	|Select number of RF channels 1 (0x1) or 2 (0x0).|
||[1]	|DDR_EDGESEL	|RW	|0x0	|Select rising edge (0x0) or falling edge (0x1) for the first part of a sample (if applicable) followed by the successive edges for the remaining parts. This only controls how the sample is delineated from the incoming data post DDR registers.|
||[0]	|PIN_MODE	|RW	|0x0	|Select interface pin mode to be clock multiplexed (0x1) or pin multiplexed (0x0). In clock multiplexed mode, samples are received on alternative clock edges. In pin multiplexed mode, samples are interleaved or grouped on the pins at the same clock edge.|
|__0x0015__	|__0x0054__	|__REG_CLK_FREQ__	|||__ADC Interface Control & Status__|
||[31:0]	|CLK_FREQ[31:0]	|RO	|0x0000	|Interface clock frequency. This is relative to the processor clock and in many cases is 100MHz. The number is represented as unsigned 16.16 format. Assuming a 100MHz processor clock the minimum is 1.523kHz and maximum is 6.554THz. The actual interface clock is CLK_FREQ * CLK_RATIO (see below). Note that the actual sampling clock may not be the same as the interface clock- software must consider device specific implementation parameters to calculate the final sampling clock.|
|__0x0016__	|__0x0058__	|__REG_CLK_RATIO__	|||__ADC Interface Control & Status__|
||[31:0]	|CLK_RATIO[31:0]	|RO	|0x0000	|Interface clock ratio - as a factor actual received clock. This is implementation specific and depends on any serial to parallel conversion and interface type (ddr/sdr/qdr).|
|__0x0017__	|__0x005c__	|__REG_STATUS__	|||__ADC Interface Control & Status__|
||[3]	|PN_ERR	|RO	|0x0	|If set, indicates pn error in one or more channels.|
||[2]	|PN_OOS	|RO	|0x0	|If set, indicates pn oos in one or more channels.|
||[1]	|OVER_RANGE	|RO	|0x0	|If set, indicates over range in one or more channels.|
||[0]	|STATUS	|RO	|0x0	|Interface status, if set indicates no errors. If not set, there are errors, software may try resetting the cores.|
|__0x0018__	|__0x0060__	|__REG_DELAY_CNTRL__ |__(Deprecated from version 9)__	|||__ADC Interface Control & Status__|
||[17]	|DELAY_SEL	|RW	|0x0	|Delay select, a 0x0 to 0x1 transition in this register initiates a delay access controlled by the registers below.|
||[16]	|DELAY_RWN	|RW	|0x0	|Delay read (0x1) or write (0x0), the delay is accessed directly (no increment or decrement) with an address corresponding to each pin, and data corresponding to the total delay.|
||[15:8]	|DELAY_ADDRESS[7:0]	|RW	|0x00	|Delay address, the range depends on the interface pins, data pins are usually at the lower range.|
||[4:0]	|DELAY_WDATA[4:0]	|RW	|0x0	|Delay write data, a value of 1 corresponds to (1/200)ns for most devices.|
|__0x0019__	|__0x0064__	|__REG_DELAY_STATUS__ |__(Deprecated from version 9)__	|||__ADC Interface Control & Status__|
||[9]	|DELAY_LOCKED	|RO	|0x0	|Indicates delay locked (0x1) state. If this bit is read 0x0, delay control has failed to calibrate the elements.|
||[8]	|DELAY_STATUS	|RO	|0x0	|If set, indicates busy status (access pending). The read data may not be valid if this bit is set.|
||[4:0]	|DELAY_RDATA[4:0]	|RO	|0x0	|Delay read data, current delay value in the elements|
|__0x001A__	|__0x0068__	|__REG_SYNC_STATUS__	|||__ADC Synchronization Status register__|
||[0]	|ADC_SYNC	|RO	|0x0	|ADC synchronization status. Will be set to 1 after the synchronization has been successfully completed|
|__0x001C__	|__0x0070__	|__REG_DRP_CNTRL__	|||__ADC Interface Control & Status__|
||[28]	|DRP_RWN	|RW	|0x0	|DRP read (0x1) or write (0x0) select (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).|
||[27:16]	|DRP_ADDRESS[11:0]	|RW	|0x00	|DRP address, designs that contain more than one DRP accessible primitives have selects based on the most significant bits (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).|
||[15:0]	|RESERVED[15:0]	|RO	|0x0000	|Reserved for backward compatibility.|
|__0x001D__	|__0x0074__	|__REG_DRP_STATUS__ |||__ADC Interface Control & Status__|
||[17]	|DRP_LOCKED	|RO	|0x0	|If set indicates that the DRP has been locked.|
||[16]	|DRP_STATUS	|RO	|0x0	|If set indicates busy (access pending). The read data may not be valid if this bit is set (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).|
||[15:0]	|RESERVED[15:0]	|RO	|0x00	|Reserved for backward compatibility.|
|__0x001E__	|__0x0078__	|__REG_DRP_WDATA__	|||__ADC DRP Write Data__|
||[15:0]	|DRP_WDATA[15:0]	|RW	|0x00	|DRP write data (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).|
|__0x001F__	|__0x007c__	|__REG_DRP_RDATA__	|||__ADC DRP Read Data__|
||[15:0]	|DRP_RDATA[15:0]	|RO	|0x00	|DRP read data (does not include GTX lanes).|
|__0x0022__	|__0x0088__	|__REG_UI_STATUS__	|||__User Interface Status__|
||[2]	|UI_OVF	|RW1C	|0x0	|User Interface overflow. If set, indicates an overflow occurred during data transfer at the user interface (FIFO interface). Software must write a 0x1 to clear this register bit.|
||[1]	|UI_UNF|RW1C	|0x0	|User Interface underflow. If set, indicates an underflow occurred during data transfer at the user interface (FIFO interface). Software must write a 0x1 to clear this register bit.|
||[0]	|UI_RESERVED	|RW1C	|0x0	|Reserved for backward compatibility.|
|__0x0028__	|__0x00a0__	|__REG_USR_CNTRL_1__	|||__ADC Interface Control & Status__|
||[7:0]	|USR_CHANMAX[7:0]	|RW	|0x00	|This indicates the maximum number of inputs for the channel data multiplexers. User may add different processing modules post data capture as another input to this common multiplexer. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
|__0x0029__	|__0x00a4__	|__REG_ADC_START_CODE__	|||__ADC Synchronization start word__|
||[31:0]	|ADC_START_CODE[31:0]	|RW	|0x00000000	|This sets the startcode that is used by the ADCs for synchronization NOT-APPLICABLE if START_CODE_DISABLE is set (0x1).|
|__0x002E__	|__0x00b8__	|__REG_ADC_GPIO_IN__	|||__ADC GPIO inputs__|
||[31:0]	|ADC_GPIO_IN[31:0]	|RO	|0x00000000	|This reads auxiliary GPI pins of the ADC core|
|__0x002F__	|__0x00bc__	|__REG_ADC_GPIO_OUT__	|||__ADC GPIO outputs__|
||[31:0]	|ADC_GPIO_OUT[31:0]	|RW	|0x00000000	|This controls auxiliary GPO pins of the ADC core NOT-APPLICABLE if GPIO_DISABLE is set (0x1).|
|__0x0030__	|__0x00c0__	|__REG_PPS_COUNTER__	|||__PPS Counter register__|
||[31:0]	|PPS_COUNTER[31:0]	|RO	|0x00000000	|Counts the core clock cycles (can be a device clock or interface clock) between two 1PPS pulse.|
|__0x0031__	|__0x00c4__	|__REG_PPS_STATUS__	|||__PPS Status register__|
||[0]	|PPS_STATUS	|RO	|0x0	|If this bit is asserted there is no incomming 1PPS signal. Maybe the source is out of sync or it's not active.|

#### JESD TPL (up_tpl_common)

|Address|Bits|Name|Type|Default|Description|
| --- | --- | --- | --- | --- | --- |
|DWORD|BYTE|
|__0x00000__|__0x0000__	|__REG_TPL_CNTRL__	|||__JESD, TPL Control__|
||[3:0]	|PROFILE_SEL	|RW	|0x00	|Selects one of the available deframer/framers from the transport layer. Valid only if PROFILE_NUM > 1.|
|__0x00001__|__0x0004__	|__REG_TPL_STATUS__	|||__JESD, TPL Status__|
||[3:0]	|PROFILE_NUM	|RO	|0x00	|Number of supported framer/deframer profiles.|
|__0x00010__|__0x0040__	|__REG_TPL_DESCRIPTOR_1__	|||__JESD, TPL descriptor for profile__|
||[7:0]	|JESD_M	|RO	|0x00	|Converter Count.|
||[15:8]|JESD_L	|RO	|0x00	|Lane Count.|
||[23:16]|JESD_S	|RO	|0x00	|Samples per Converter per Frame.|
||[7:0]	|JESD_F	|RO	|0x00	|Octets per Frame per Lane.|
|__0x00011__|__0x0044__	|__REG_TPL_DESCRIPTOR_2__	|||__JESD, TPL descriptor for profile__|
||[7:0]	|JESD_N	|RO	|0x00	|Converter Resolution.|
||[15:8]|JESD_NP	|RO	|0x00	|Total Number of Bits per Sample.|
|__0x00012__|__0x0048__	|__REG\_\*__	|||__Profile 1, similar to registers 0x00010 to 0x00011.__|
|__0x00014__|__0x0050__	|__REG\_\*__	|||__Profile 2, similar to registers 0x00010 to 0x00011.__|


#### ADC Channel (axi_ad*)

|Address|Bits|Name|Type|Default|Description|
| --- | --- | --- | --- | --- | --- |
|DWORD|BYTE|
|__0x0000__	|__0x0000__	|__REG_CHAN_CNTRL__	|||__ADC Interface Control & Status__|
||[11]	|ADC_LB_OWR	|RW	|0x0	|If set, forces ADC_DATA_SEL to 1, enabling data loopback|
||[10]	|ADC_PN_SEL_OWR	|RW	|0x0	|If set, forces ADC_PN_SEL to 0x9, device specific pn (e.g. ad9361) If both ADC_PN_TYPE_OWR and ADC_PN_SEL_OWR are set, they are ignored|
||[9]	|IQCOR_ENB	|RW	|0x0	|if set, enables IQ correction or scale correction. NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
||[8]	|DCFILT_ENB	|RW	|0x0	|if set, enables DC filter (to disable DC offset, set offset value to 0x0). NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
||[6]	|FORMAT_SIGNEXT	|RW	|0x0	|if set, enables sign extension (applicable only in 2's complement mode). The data is always sign extended to the nearest byte boundary. NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[5]	|FORMAT_TYPE	|RW	|0x0	|Select offset binary (0x1) or 2's complement (0x0) data type. This sets the incoming data type and is required by the post processing modules for any data conversion. NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[4]	|FORMAT_ENABLE	|RW	|0x0	|Enable data format conversion (see register bits above). NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[3]	|RESERVED	|RO	|0x0	|Reserved for backward compatibility.|
||[2]	|RESERVED	|RO	|0x0	|Reserved for backward compatibility.|
||[1]	|ADC_PN_TYPE_OWR	|RW	|0x0	|If set, forces ADC_PN_SEL to 0x1, modified pn23 If both ADC_PN_TYPE_OWR and ADC_PN_SEL_OWR are set, they are ignored|
||[0]	|ENABLE	|RW	|0x0	|If set, enables channel. A 0x0 to 0x1 transition transfers all the control signals to the respective channel processing module. If a channel is part of a complex signal (I/Q), even channel is the master and the odd channel is the slave. Though a single control is used, both must be individually selected.|
|__0x0001__	|__0x0004__	|__REG_CHAN_STATUS__	|||__ADC Interface Control & Status__|
||[2]	|PN_ERR	|RW1C	|0x0	|PN errors. If set, indicates spurious mismatches in sync state. This bit is cleared if OOS is set and is only indicates errors when OOS is cleared.|
||[1]	|PN_OOS	|RW1C	|0x0	|PN Out Of Sync. If set, indicates an OOS status. OOS is set, if 64 consecutive patterns mismatch from the expected pattern. It is cleared, when 16 consecutive patterns match the expected pattern.|
||[0]	|OVER_RANGE	|RW1C	|0x0	|If set, indicates over range. Note that over range is independent of the data path, it indicates an over range over a data transfer period. Software must first clear this bit before initiating a transfer and monitor afterwards.|
|__0x0004__	|__0x0010__	|__REG_CHAN_CNTRL_1__	|||__ADC Interface Control & Status__|
||[31:16]	|DCFILT_OFFSET[15:0]	|RW	|0x0000	|DC removal (if equipped) offset. This is a 2's complement number added to the incoming data to remove a known DC offset. NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
||[15:0]	|DCFILT_COEFF[15:0]	|RW	|0x0000	|DC removal filter (if equipped) coefficient. The format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
|__0x0005__	|__0x0014__	|__REG_CHAN_CNTRL_2__	|||__ADC Interface Control & Status__|
||[31:16]	|IQCOR_COEFF_1[15:0]	|RW	|0x0000	|IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the scale value and the format is 1.1.14 (sign, integer and fractional bits). If matrix multiplication is used, this is the channel I coefficient and the format is 1.1.14 (sign, integer and fractional bits). If SCALECORRECTION_ONLY is set, this implements the scale value correction for the current channel with the format 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
||[15:0]	|IQCOR_COEFF_2[15:0]	|RW	|0x0000	|IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the offset value and the format is 2's complement. If matrix multiplication is used, this is the channel Q coefficient and the format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
|__0x0006__	|__0x0018__	|__REG_CHAN_CNTRL_3__	|||__ADC Interface Control & Status__|
||[19:16]	|ADC_PN_SEL[3:0]	|RW	|0x0	|Selects the PN monitor sequence type (available only if ADC supports it). 0x0: pn9a (device specific, modified pn9) 0x1: pn23a (device specific, modified pn23) 0x4: pn7 (standard O.150) 0x5: pn15 (standard O.150) 0x6: pn23 (standard O.150) 0x7: pn31 (standard O.150) 0x9: pnX (device specific, e.g. ad9361)|
||[3:0]	|ADC_DATA_SEL[3:0]	|RW	|0x0	|Selects the data source to DMA. 0x0: input data (ADC) 0x1: loopback data (DAC)|
|__0x0008__	|__0x0020__	|__REG_CHAN_USR_CNTRL_1__	|||__ADC Interface Control & Status__|
||[25]	|USR_DATATYPE_BE	|RO	|0x0	|The user data type format- if set, indicates big endian (default is little endian). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[24]	|USR_DATATYPE_SIGNED	|RO	|0x0	|The user data type format- if set, indicates signed (2's complement) data (default is unsigned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[23:16]	|USR_DATATYPE_SHIFT[7:0]	|RO	|0x00	|The user data type format- the amount of right shift for actual samples within the total number of bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[15:8]	|USR_DATATYPE_TOTAL_BITS[7:0]	|RO	|0x00	|The user data type format- number of total bits used for a sample. The total number of bits must be an integer multiple of 8 (byte aligned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[7:0]	|USR_DATATYPE_BITS[7:0]	|RO	|0x00	|The user data type format- number of bits in a sample. This indicates the actual sample data bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
|__0x0009__	|__0x0024__	|__REG_CHAN_USR_CNTRL_2__	|||__ADC Interface Control & Statusv|
||[31:16]	|USR_DECIMATION_M[15:0]	|RW	|0x0000	|This holds the user decimation M value of the channel that is currently being selected on the multiplexer above. The total decimation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[15:0]	|USR_DECIMATION_N[15:0]	|RW	|0x0000	|This holds the user decimation N value of the channel that is currently being selected on the multiplexer above. The total decimation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
|__0x0010__	|__0x0040__	|__REG\_\*__	|||__Channel 1, similar to register 0x100 to 0x10f.__|
|__0x0020__	|__0x0080__	|__REG\_\*__	|||__Channel 2, similar to register 0x100 to 0x10f.__|
|__0x00F0__	|__0x03c0__	|__REG\_\*__	|||__Channel 15, similar to register 0x100 to 0x10f.v|Address|Bits|Name|Type|Default|Description|
| --- | --- | --- | --- | --- | --- |
|DWORD|BYTE|
|__0x0000__	|__0x0000__	|__REG_CHAN_CNTRL__	|||__ADC Interface Control & Status__|
||[11]	|ADC_LB_OWR	|RW	|0x0	|If set, forces ADC_DATA_SEL to 1, enabling data loopback|
||[10]	|ADC_PN_SEL_OWR	|RW	|0x0	|If set, forces ADC_PN_SEL to 0x9, device specific pn (e.g. ad9361) If both ADC_PN_TYPE_OWR and ADC_PN_SEL_OWR are set, they are ignored|
||[9]	|IQCOR_ENB	|RW	|0x0	|if set, enables IQ correction or scale correction. NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
||[8]	|DCFILT_ENB	|RW	|0x0	|if set, enables DC filter (to disable DC offset, set offset value to 0x0). NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
||[6]	|FORMAT_SIGNEXT	|RW	|0x0	|if set, enables sign extension (applicable only in 2's complement mode). The data is always sign extended to the nearest byte boundary. NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[5]	|FORMAT_TYPE	|RW	|0x0	|Select offset binary (0x1) or 2's complement (0x0) data type. This sets the incoming data type and is required by the post processing modules for any data conversion. NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[4]	|FORMAT_ENABLE	|RW	|0x0	|Enable data format conversion (see register bits above). NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[3]	|RESERVED	|RO	|0x0	|Reserved for backward compatibility.|
||[2]	|RESERVED	|RO	|0x0	|Reserved for backward compatibility.|
||[1]	|ADC_PN_TYPE_OWR	|RW	|0x0	|If set, forces ADC_PN_SEL to 0x1, modified pn23 If both ADC_PN_TYPE_OWR and ADC_PN_SEL_OWR are set, they are ignored|
||[0]	|ENABLE	|RW	|0x0	|If set, enables channel. A 0x0 to 0x1 transition transfers all the control signals to the respective channel processing module. If a channel is part of a complex signal (I/Q), even channel is the master and the odd channel is the slave. Though a single control is used, both must be individually selected.|
|__0x0001__	|__0x0004__	|__REG_CHAN_STATUS__	|||__ADC Interface Control & Status__|
||[2]	|PN_ERR	|RW1C	|0x0	|PN errors. If set, indicates spurious mismatches in sync state. This bit is cleared if OOS is set and is only indicates errors when OOS is cleared.|
||[1]	|PN_OOS	|RW1C	|0x0	|PN Out Of Sync. If set, indicates an OOS status. OOS is set, if 64 consecutive patterns mismatch from the expected pattern. It is cleared, when 16 consecutive patterns match the expected pattern.|
||[0]	|OVER_RANGE	|RW1C	|0x0	|If set, indicates over range. Note that over range is independent of the data path, it indicates an over range over a data transfer period. Software must first clear this bit before initiating a transfer and monitor afterwards.|
|__0x0004__	|__0x0010__	|__REG_CHAN_CNTRL_1__	|||__ADC Interface Control & Status__|
||[31:16]	|DCFILT_OFFSET[15:0]	|RW	|0x0000	|DC removal (if equipped) offset. This is a 2's complement number added to the incoming data to remove a known DC offset. NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
||[15:0]	|DCFILT_COEFF[15:0]	|RW	|0x0000	|DC removal filter (if equipped) coefficient. The format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
|__0x0005__	|__0x0014__	|__REG_CHAN_CNTRL_2__	|||__ADC Interface Control & Status__|
||[31:16]	|IQCOR_COEFF_1[15:0]	|RW	|0x0000	|IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the scale value and the format is 1.1.14 (sign, integer and fractional bits). If matrix multiplication is used, this is the channel I coefficient and the format is 1.1.14 (sign, integer and fractional bits). If SCALECORRECTION_ONLY is set, this implements the scale value correction for the current channel with the format 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
||[15:0]	|IQCOR_COEFF_2[15:0]	|RW	|0x0000	|IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the offset value and the format is 2's complement. If matrix multiplication is used, this is the channel Q coefficient and the format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
|__0x0006__	|__0x0018__	|__REG_CHAN_CNTRL_3__	|||__ADC Interface Control & Status__|
||[19:16]	|ADC_PN_SEL[3:0]	|RW	|0x0	|Selects the PN monitor sequence type (available only if ADC supports it). 0x0: pn9a (device specific, modified pn9) 0x1: pn23a (device specific, modified pn23) 0x4: pn7 (standard O.150) 0x5: pn15 (standard O.150) 0x6: pn23 (standard O.150) 0x7: pn31 (standard O.150) 0x9: pnX (device specific, e.g. ad9361)|
||[3:0]	|ADC_DATA_SEL[3:0]	|RW	|0x0	|Selects the data source to DMA. 0x0: input data (ADC) 0x1: loopback data (DAC)|
|__0x0008__	|__0x0020__	|__REG_CHAN_USR_CNTRL_1__	|||__ADC Interface Control & Status__|
||[25]	|USR_DATATYPE_BE	|RO	|0x0	|The user data type format- if set, indicates big endian (default is little endian). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[24]	|USR_DATATYPE_SIGNED	|RO	|0x0	|The user data type format- if set, indicates signed (2's complement) data (default is unsigned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[23:16]	|USR_DATATYPE_SHIFT[7:0]	|RO	|0x00	|The user data type format- the amount of right shift for actual samples within the total number of bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[15:8]	|USR_DATATYPE_TOTAL_BITS[7:0]	|RO	|0x00	|The user data type format- number of total bits used for a sample. The total number of bits must be an integer multiple of 8 (byte aligned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[7:0]	|USR_DATATYPE_BITS[7:0]	|RO	|0x00	|The user data type format- number of bits in a sample. This indicates the actual sample data bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
|__0x0009__	|__0x0024__	|__REG_CHAN_USR_CNTRL_2__	|||__ADC Interface Control & Statusv|
||[31:16]	|USR_DECIMATION_M[15:0]	|RW	|0x0000	|This holds the user decimation M value of the channel that is currently being selected on the multiplexer above. The total decimation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[15:0]	|USR_DECIMATION_N[15:0]	|RW	|0x0000	|This holds the user decimation N value of the channel that is currently being selected on the multiplexer above. The total decimation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
|__0x0010__	|__0x0040__	|__REG\_\*__	|||__Channel 1, similar to register 0x100 to 0x10f.__|
|__0x0020__	|__0x0080__	|__REG\_\*__	|||__Channel 2, similar to register 0x100 to 0x10f.__|
|__0x00F0__	|__0x03c0__	|__REG\_\*__	|||__Channel 15, similar to register 0x100 to 0x10f.__|

## Theory of Operation

### Interfaces and Signals

#### Configuration Interface

The peripheral features a register map configuration interface that can be accessed through the AXI4-Lite ''S_AXI'' port. The register map can be used to configure the peripherals operational parameters, query the current status of the device and query the features supported by the device. 

#### Link layer interface
The link layer interface description can be found in the [User Data Interface](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_rx#user-data-interface-rx_data) section of the [JESD204B Link Receive Peripheral](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_rx) IP.

#### Application layer interface

The application layer is connected to the deframer block output. The deframer module creates sample data from the lane mapped and formatted JESD204 link data based on the specified deframer configuration.

The data in the application layer interface __adc_data__ has the following layout: 

     MSB                                                                  LSB 
    [ MmSn, ..., MmS1, MnS0, ..., M1Sn, ... M1S1, M1S0, M0Sn, ... M0S1, M0S0 ] 
 
Where MjSi refers to the i-th sample of the j-th converter. With m being the number of converters and n the number 
of samples per converter per beat.

The core asserts the __enable__ signal for each channel that is enabled by the software. 

#### Clock Monitor

The __REG_STATUS__ (__0x054__) register __CLK_FREQ__ field allows to determine the clock rate of the device clock (__link_clk__) relative to the AXI interface clock (__s_axi_aclk__). This can be used to verify that the device clock is running at the expected rate. 

The number is represented as unsigned 16.16 format. Assuming a 100MHz processor clock this corresponds to a resolution of 1.523kHz per LSB. A raw value of 0 indicates that the link clock is currently not active.

#### Data Formatter
The component is configured by the __REG_CHAN_CNTRL__ register __FORMAT_SIGNEXT,FORMAT_TYPE,FORMAT_ENABLE__ fields. 
The block introduces one clock cycle latency. 

#### PRBS Check
The block can monitor and compare the incoming deframed raw data against PN9 or PN23 patterns selected by the __ADC_PN_SEL__ field of __REG_CHAN_CNTRL_3__ register.

| ADC_PN_SEL | PN   |
| --- | ---|
|0          |PN9  |
|others     |PN23 |

For each channel mismatches are reported in __PN_ERR__ and __PN_OOS__ fields of the __REG_CHAN_STATUS__ register.

### Software Support

<note important>To ensure correct operation it is highly recommended to use the Analog Devices provided JESD204B software packages for interfacing the peripheral. Analog Devices is not able to provide support in case issues arise from using custom low-level software for interfacing the peripheral.</note>

### Restrictions
Reduced number of octets-per-frame (__F__) settings. The following values are supported by the peripheral: 1, 2, 4 

### Supported Devices

  * [AD6673](http://www.analog.com/AD6673)
  * [AD6674](http://www.analog.com/AD6673)
  * [AD6676](http://www.analog.com/AD6676)
  * [AD6677](http://www.analog.com/AD6677)
  * [AD6684](http://www.analog.com/AD6684)
  * [AD6688](http://www.analog.com/AD6688)
  * [AD9208](http://www.analog.com/AD9208)
  * [AD9234](http://www.analog.com/AD9234)
  * [AD9250](http://www.analog.com/AD9250)
  * [AD9625](http://www.analog.com/AD9625)
  * [AD9656](http://www.analog.com/AD9656)
  * [AD9680](http://www.analog.com/AD9680)
  * [AD9683](http://www.analog.com/AD9683)
  * [AD9690](http://www.analog.com/AD9690)
  * [AD9691](http://www.analog.com/AD9691)
  * [AD9694](http://www.analog.com/AD9694)

### Technical Support

Analog Devices will provide limited online support for anyone using the core with Analog Devices components (ADC, DAC, Video, Audio, etc) via the [EngineerZone](https://ez.analog.com/community/fpga).

__[Return to JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework)__

__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

<br>  

|||
| --- | --- |
|Information from this site was obtained from |<a href="https://wiki.analog.com/resources/fpga/peripherals/jesd204/jesd204_tpl_adc"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/>|

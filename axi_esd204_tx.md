# JESD204B Link Transmit Peripheral

The Analog Devices JESD204B Link Transmit Peripheral implements the link layer handling of a JESD204B transmit logic device. This includes handling of the SYSREF and SYNC~ and controlling the [link state machine](#link-state-machine) accordingly as well as performing per lane scrambling and character replacement.

To form a complete JESD204B transmit logic device it has to be combined with a [PHY layer](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd201b-ip-stack#physical-layer) and [transport layer](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd201b-ip-stack#transport-layer) peripheral.

## Features

  * Subclass 0 and Subclass 1 support
  * Deterministic Latency (for Subclass 1 operation)
  * Runtime re-configurability through memory-mapped register interface (AXI4)
  * Interrupts for event notification
  * Diagnostics
  * Max Lanerate: 15 Gbps
  * Low Latency
  * Independent per lane enable/disable

## Block Diagram

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/axi_jesd204_tx.png" width="700" />

## Synthesis Configuration Parameters

<table>
 <tr>
   <th>Name</th>
   <th>Description</th>
   <th>Default</th>
 </tr>
 <tr>
   <td>ID</td>
   <td>Instance identification number</td>
   <td>0</td>
 </tr>
 <tr>
   <td>NUM_LANES</td>
   <td>Number of lanes supported by the peripheral.<br /> Equivalent to JESD204 <strong>L</strong> parameter.</td>
   <td>4</td>
 </tr>
 <tr>
   <td>NUM_CHANNELS</td>
   <td>Number of converters supported by the peripheral.<br />Equivalent to JESD204 <strong>M</strong> parameter.</td>
   <td>2</td>
 </tr>
 <tr>
   <td>SAMPLES_PER_FRAME</td>
   <td>Number of samples per frame.<br />Equivalent to JESD204 <strong>S</strong> parameter.</td>
   <td>1</td>
 </tr>
 <tr>
   <td>CONVERTER_RESOLUTION</td>
   <td>Resolution of the converter.<br />Equivalent to JESD204 <strong>N</strong> parameter.</td>
   <td>16</td>
 </tr>
 <tr>
   <td>BITS_PER_SAMPLE</td>
   <td>Number of bits per sample.<br />Equivalent to JESD204 <strong>NP</strong> parameter.</td>
   <td>16</td>
 </tr>
 <tr>
   <td>OCTETS_PER_BEAT</td>
   <td>Number of bytes per beat for each link.</td>
   <td>4</td>
 </tr>
</table>

## Signal and Interface Pins

<table>
 <tr>
   <th>Name</th>
   <th>Type</th>
   <th>Description</th>
 </tr>
 <tr>
   <td>s_axi_aclk</td>
   <td>Clock</td>
   <td>All <strong>S_AXI</strong> signals are synchronous to this clock.</td>
 </tr>
 <tr>
   <td>s_axi_aresetn</td>
   <td>Synchronous active low reset</td>
   <td>Resets the internal state of the peripheral.</td>
 </tr>
 <tr>
   <td>S_AXI</td>
   <td>AXI4-Lite bus slave</td>
   <td>Memory mapped AXI-lite bus that provides access to modules register map.</td>
 </tr>
 <tr>
   <td>Link layer interface</td>
   <td></td>
   <td></td>
 </tr>
 <tr>
   <td>link_clk</td>
   <td>Clock</td>
   <td>Device clock for the JESD204B interface. <br />Must be line clock / 40 for correct operation.</td>
 </tr>
 <tr>
   <td>LINK_DATA</td>
   <td>AXI4-Streaming interface slave</td>
   <td>JESD204 link data interface.</td>
 </tr>
 <tr>
   <td>Application layer interface</td>
   <td></td>
   <td></td>
 </tr>
 <tr>
   <td>enable</td>
   <td>Output</td>
   <td>Channel enable indicator.</td>
 </tr>
 <tr>
   <td>adc_valid</td>
   <td>Output</td>
   <td>Qualifier signal for each channel.  Always '1'.</td>
 </tr>
 <tr>
   <td>adc_data</td>
   <td>Output</td>
   <td>Raw application layer data, every channel concatenated.</td>
 </tr>
 <tr>
   <td>adc_dovf</td>
   <td>Input</td>
   <td>Application layer overflow.</td>
 </tr>
</table>

The S_AXI interface is synchronous to the s_axi_aclk clock. All other signals and interfaces are synchronous to the device_clk clock.

## Register Map

The register map of the core contains instances of several generic register maps like ADC common, ADC channel, DAC common, DAC channel etc. The following table presents the base addresses of each instance, after that can be found the detailed description of each generic register map. The absolute address of a register should be calculated by adding the instance base address to the registers relative address.

### Register Map base addresses

<table>
 <tr>
   <th>Address</th>
   <th></th>
   <th>Name</th>
   <th>Description</th>
 </tr>
 <tr>
   <td>DWORD</td>
   <td>BYTE</td>
   <td></td>
   <td></td>
 </tr>
 <tr>
   <td>0x0000</td>
   <td>0x0000 </td>
   <td>BASE</td>
   <td>See the <a href="#base-common-to-all-cores">Base (common to all cores)</a> table for more detail</td>
 </tr>
 <tr>
   <td>0x0010</td>
   <td>0x0040</td>
   <td>ADC COMMON</td>
   <td>See the <a href="#adc-common-axi_ad">ADC Common (axi_ad*)</a> table for more detail</td>
 </tr>
 <tr>
   <td>0x0080</td>
   <td>0x0200</td>
   <td>ADC TPL</td>
   <td>See the <a href="#jesd-tpl-up_tpl_common">JESD TPL</a> table for more detail</td>
 </tr>
 <tr>
   <td>0x0100</td>
   <td>0x0400</td>
   <td>ADC CHANNELS</td>
   <td>See the <a href="#adc-channel-axi_ad">ADC Channel</a> table for more detail</td>
 </tr>
</table>

#### Base (common to all cores)

<table width="1000">
 <tr>
   <th>Address</th>
   <th>Bits</th>
   <th>Name</th>
   <th>Type</th>
   <th>Default</th>
   <th>Description width="300"</th>
 </tr>
 <tr>
   <td>DWORD</td>
   <td>BYTE</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
 </tr>
 <tr>
   <td><strong>0x0000</strong></td>
   <td><strong>0x0000</strong></td>
   <td><strong>REG_VERSION</strong></td>
   <td></td>
   <td></td>
   <td><strong>Version and Scratch Registers</td></strong>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>VERSION[31:0]</td>
   <td>RO</td>
   <td>0x00000000</td>
   <td>Version number. Unique to all cores.</td>
 </tr>
 <tr>
   <td><strong>0x0001</strong></td>
   <td><strong>0x0004</strong></td>
   <td><strong>REG_ID</strong></td>
   <td></td>
   <td></td>
   <td><strong>Version and Scratch Registers</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>ID[31:0]</td>
   <td>RO</td>
   <td>0x00000000</td>
   <td>Instance identifier number.</td>
 </tr>
 <tr>
   <td><strong>0x0002</strong></td>
   <td><strong>0x0008</strong></td>
   <td><strong>REG_SCRATCH</strong></td>
   <td></td>
   <td></td>
   <td><strong>Version and Scratch Registers</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>SCRATCH[31:0]</td>
   <td>RW</td>
   <td>0x00000000</td>
   <td>Scratch register.</td>
 </tr>
 <tr>
   <td><strong>0x0003</strong></td>
   <td><strong>0x000c</strong></td>
   <td><strong>REG_CONFIG</strong></td>
   <td></td>
   <td></td>
   <td><strong>Version and Scratch Registers</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[0]</td>
   <td>IQCORRECTION_DISABLE</td>
   <td>RO</td>
   <td>0x0</td>
   <td>Ifset, indicates tdat tde IQ Correction module was not implemented. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td></td>
   <td>[1]</td>
   <td>DCFILTER_DISABLE</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates tdat tde DC Filter module was not implemented. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td></td>
   <td>[2]</td>
   <td>DATAFORMAT_DISABLE</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates tdat tde Data Format module was not implemented. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td></td>
   <td>[3]</td>
   <td>USERPORTS_DISABLE</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates tdat tde logic related to tde User Data Format. (e.g. decimation) was not implemented. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td></td>
   <td>[4]</td>
   <td>MODE_1R1T</td>
   <td>RO</td>	
   <td>0x0</td>
   <td>If set, indicates tdat tde core was implemented in 1 channel mode. (e.g. refer to AD9361 data sheet)</td>
 </tr>
 <tr>
   <td></td>
   <td>[5]</td>
   <td>DELAY_CONTROL_DISABLE</td>
   <td>RO</td>
   <td>0x0</td>  
   <td>If set, indicates tdat tde delay control is disabled for tdis IP. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td></td>
   <td>[6]</td>
   <td>DDS_DISABLE</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates tdat tde DDS is disabled for tdis IP. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td></td>
   <td>[7]</td>
   <td>CMOS_OR_LVDS_N</td>
   <td>RO</td>
   <td>0x0</td>
   <td>CMOS or LVDS mode is used for tde interface. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td></td>
   <td>[8]</td>
   <td>PPS_RECEIVER_ENABLE</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates tde PPS receiver is enabled. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td></td>
   <td>[9]</td>
   <td>SCALECORRECTION_ONLY</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates tdat tde IQ Correction module implements only scale correction. IQ correction must be enabled. (as a result of a configuration of tde IP instance)</td>
 </tr>
 <tr>
   <td><strong>0x0004</strong></td>
   <td><strong>0x0010</strong></td>
   <td><strong>REG_PPS_IR_MASK</strong></td>
   <td></td>
   <td></td>
   <td><strong>PPS Interrupt mask</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[0]</td>
   <td>PPS_IRQ_MASK</td>
   <td>RW</td>
   <td>0x1</td>
   <td>Mask bit for tde 1PPS receiver interrupt</tr>
</table>

#### ADC Common (axi_ad*)

<table>
 <tr>
   <th>Address</th>
   <th>Bits</th>
   <th>Name</th>
   <th>Type</th>
   <th>Default</th>
   <th>Description</th>
 </tr>
 <tr>
   <td>DWORD</td>
   <td>BYTE</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
 </tr>
 <tr>
   <td><strong>0x0010</strong></td>
   <td><strong>0x0040</strong></td>
   <td><strong>REG_RSTN</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[2]</td>
   <td>CE_N</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Clock enable, default is enabled(0x0). An inverse version of the signal is exported out of the module to control clock enables</td>
 </tr>
 <tr>
   <td></td>
   <td>[1]</td>
   <td>MMCM_RSTN</td>
   <td>RW</td>
   <td>0x0</td>
   <td>MMCM reset only (required for DRP access). Reset, default is IN-RESET (0x0), software must write 0x1 to bring up the core.</td>
 </tr>
 <tr>
   <td></td>
   <td>[0]</td>
   <td>RSTN</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Reset, default is IN-RESET (0x0), software must write 0x1 to bring up the core.</td>
 </tr>
 <tr>
   <td><strong>0x0011</strong></td>
   <td><strong>0x0044</strong></td>
   <td><strong>REG_CNTRL</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[3]</td>
   <td>SYNC</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Initialize synchronization between multiple ADCs</td>
 </tr>
 <tr>
   <td></td>
   <td>[2]</td>
   <td>R1_MODE</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Select number of RF channels 1 (0x1) or 2 (0x0).</td>
 </tr>
 <tr>
   <td></td>
   <td>[1]</td>
   <td>DDR_EDGESEL</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Select rising edge (0x0) or falling edge (0x1) for the first part of a sample (if applicable) followed by the successive edges for the remaining parts. This only controls how the sample is delineated from the incoming data post DDR registers.</td>
 </tr>
 <tr>
   <td></td>
   <td>[0]</td>
   <td>PIN_MODE</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Select interface pin mode to be clock multiplexed (0x1) or pin multiplexed (0x0). In clock multiplexed mode, samples are received on alternative clock edges. In pin multiplexed mode, samples are interleaved or grouped on the pins at the same clock edge.</td>
 </tr>
 <tr>
   <td><strong>0x0015</strong></td>
   <td><strong>0x0054</strong></td>
   <td><strong>REG_CLK_FREQ</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>CLK_FREQ[31:0]</td>
   <td>RO</td>
   <td>0x0000</td>
   <td>Interface clock frequency. This is relative to the processor clock and in many cases is 100MHz. The number is represented as unsigned 16.16 format. Assuming a 100MHz processor clock the minimum is 1.523kHz and maximum is 6.554THz. The actual interface clock is CLK_FREQ * CLK_RATIO (see below). Note that the actual sampling clock may not be the same as the interface clock- software must consider device specific implementation parameters to calculate the final sampling clock.</td>
 </tr>
 <tr>
   <td><strong>0x0016</strong></td>
   <td><strong>0x0058</strong></td>
   <td><strong>REG_CLK_RATIO</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>CLK_RATIO[31:0]</td>
   <td>RO</td>
   <td>0x0000</td>
   <td>Interface clock ratio - as a factor actual received clock. This is implementation specific and depends on any serial to parallel conversion and interface type (ddr/sdr/qdr).</td>
 </tr>
 <tr>
   <td><strong>0x0017</strong></td>
   <td><strong>0x005C</strong></td>
   <td><strong>REG_CLK_RATIO</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[3]</td>
   <td>PN_ERR</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates pn error in one or more channels.</td>
 </tr>
 <tr>
   <td></td>
   <td>[2]</td>
   <td>PN_OOS</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates pn oos in one or more channels.</td>
 </tr>
 <tr>
   <td></td>
   <td>[1]</td>
   <td>OVER_RANGE</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates over range in one or more channels.</td>
 </tr>
 <tr>
   <td></td>
   <td>[0]</td>
   <td>STATUS</td>
   <td>RO</td>
   <td>0x0</td>
   <td>Interface status, if set indicates no errors. If not set, there are errors, software may try resetting the cores.</td>
 </tr>
 <tr>
   <td><strong>0x0018</strong></td>
   <td><strong>0x0060</strong></td>
   <td><strong>REG_DELAY_CNTRL</strong></td>
   <td>(Deprecated from version 9)</td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[17]</td>
   <td>DELAY_SEL</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Delay select, a 0x0 to 0x1 transition in this register initiates a delay access controlled by the registers below.</td>
 </tr>
 <tr>
   <td></td>
   <td>[16]</td>
   <td>DELAY_RWN</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Delay read (0x1) or write (0x0), the delay is accessed directly (no increment or decrement) with an address corresponding to each pin, and data corresponding to the total delay.</td>
 </tr>
 <tr>
   <td></td>
   <td>[15:8]</td>
   <td>DELAY_ADDRESS[7:0]</td>
   <td>RW</td>
   <td>0x00</td>
   <td>Delay address, the range depends on the interface pins, data pins are usually at the lower range.</td>
 </tr>
 <tr>
   <td></td>
   <td>[4:0]</td>
   <td>DELAY_WDATA[4:0]</td>
   <td>RW</td>
   <td>0x0</td>
   <td>Delay write data, a value of 1 corresponds to (1/200)ns for most devices.</td>
 </tr>
 <tr>
   <td><strong>0x0019</strong></td>
   <td><strong>0x0064</strong></td>
   <td><strong>REG_DELAY_STATUS</strong></td>
   <td>(Deprecated from version 9)</td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[9]</td>
   <td>DELAY_LOCKED</td>
   <td>RO</td>
   <td>0x0</td>
   <td>Indicates delay locked (0x1) state. If this bit is read 0x0, delay control has failed to calibrate the elements.</td>
 </tr>
 <tr>
   <td></td>
   <td>[8]</td>
   <td>DELAY_STATUS</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set, indicates busy status (access pending). The read data may not be valid if this bit is set.</td>
 </tr>
 <tr>
   <td></td>
   <td>[4:0]</td>
   <td>DELAY_RDATA[4:0]</td>
   <td>RO</td>
   <td>0x0</td>
   <td>Delay read data, current delay value in the elements</td>
 </tr>
 <tr>
   <td><strong>0x001A</strong></td>
   <td><strong>0x0068</strong></td>
   <td><strong>REG_SYNC_STATUS</strong></td>
   <td>(Deprecated from version 9)</td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[0]</td>
   <td>ADC_SYNC</td>
   <td>RO</td>
   <td>0x0</td>
   <td>ADC synchronization status. Will be set to 1 after the synchronization has been successfully completed</td>
 </tr>
 <tr>
   <td><strong>0x001C</strong></td>
   <td><strong>0x0070</strong></td>
   <td><strong>REG_DRP_CNTRL</strong></td>
   <td>(Deprecated from version 9)</td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[28]</td>
   <td>DRP_RWN</td>
   <td>RW</td>
   <td>0x0</td>
   <td>DRP read (0x1) or write (0x0) select (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).</td>
 </tr>
 <tr>
   <td></td>
   <td>[27:16]</td>
   <td>DRP_ADDRESS[11:0]</td>
   <td>RW</td>
   <td>0x00</td>
   <td>DRP address, designs that contain more than one DRP accessible primitives have selects based on the most significant bits (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).</td>
 </tr>
 <tr>
   <td></td>
   <td>[15:0]</td>
   <td>RESERVED[15:0]</td>
   <td>RO</td>
   <td>0x0000</td>
   <td>Reserved for backward compatibility.</td>
 </tr>
 <tr>
   <td><strong>0x001D</strong></td>
   <td><strong>0x0074</strong></td>
   <td><strong>REG_DRP_STATUS</strong></td>
   <td>(Deprecated from version 9)</td>
   <td></td>
   <td><strong>ADC Interface Control & Status</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[17]</td>
   <td>DRP_LOCKED</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set indicates that the DRP has been locked.</td>
 </tr>
 <tr>
   <td></td>
   <td>[16]</td>
   <td>DRP_STATUS</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If set indicates busy (access pending). The read data may not be valid if this bit is set (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).</td>
 </tr>
 <tr>
   <td></td>
   <td>[15:0]</td>
   <td>RESERVED[15:0]</td>
   <td>RO</td>
   <td>0x00</td>
   <td>Reserved for backward compatibility.</td>
 </tr>
 <tr>
   <td><strong>0x001E</strong></td>
   <td><strong>0x0078</strong></td>
   <td><strong>REG_DRP_WDATA</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC DRP Write Data</td>
 </tr>
 <tr>
   <td></td>
   <td>[15:0]</td>
   <td>DRP_WDATA[15:0]</td>
   <td>RW</td>
   <td>0x00</td>
   <td>DRP write data (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).</td>
 </tr>
 <tr>
   <td><strong>0x001F</strong></td>
   <td><strong>0x007C</strong></td>
   <td><strong>REG_DRP_RDATA</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC DRP Read Data</td>
 </tr>
 <tr>
   <td></td>
   <td>[15:0]</td>
   <td>DRP_RDATA[15:0]</td>
   <td>RO</td>
   <td>0x00</td>
   <td>DRP read data (does not include GTX lanes).</td>
 </tr>
 <tr>
   <td><strong>0x0022</strong></td>
   <td><strong>0x0088</strong></td>
   <td><strong>REG_UI_STATUS</strong></td>
   <td></td>
   <td></td>
   <td><strong>User Interface Status</td>
 </tr>
 <tr>
   <td></td>
   <td>[2]</td>
   <td>UI_OVF</td>
   <td>RW1C</td>
   <td>0x0</td>
   <td>User Interface overflow. If set, indicates an overflow occurred during data transfer at the user interface (FIFO interface). Software must write a 0x1 to clear this register bit.</td>
 </tr>
 <tr>
   <td></td>
   <td>[1]</td>
   <td>UI_UNF</td>
   <td>RW1C</td>
   <td>0x0</td>
   <td>User Interface underflow. If set, indicates an underflow occurred during data transfer at the user interface (FIFO interface). Software must write a 0x1 to clear this register bit.</td>
 </tr>
 <tr>
   <td></td>
   <td>[0]</td>
   <td>UI_RESERVED</td>
   <td>RW1C</td>
   <td>0x0</td>
   <td>Reserved for backward compatibility.</td>
 </tr>
 <tr>
   <td><strong>0x0028</strong></td>
   <td><strong>0x00A0</strong></td>
   <td><strong>REG_USR_CNTRL_1</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC Interface Control & Status</td>
 </tr>
 <tr>
   <td></td>
   <td>[7:0]</td>
   <td>USR_CHANMAX[7:0]</td>
   <td>RW</td>
   <td>0x00</td>
   <td>This indicates the maximum number of inputs for the channel data multiplexers. User may add different processing modules post data capture as another input to this common multiplexer. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).</td>
 </tr>
 <tr>
   <td><strong>0x0029</strong></td>
   <td><strong>0x00A4</strong></td>
   <td><strong>REG_ADC_START_CODE</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC Synchronization start word</td>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>ADC_START_CODE[31:0]</td>
   <td>RW</td>
   <td>0x00000000</td>
   <td>This sets the startcode that is used by the ADCs for synchronization NOT-APPLICABLE if START_CODE_DISABLE is set (0x1).</td>
 </tr>
 <tr>
   <td><strong>0x002E</strong></td>
   <td><strong>0x00B8</strong></td>
   <td><strong>REG_ADC_GPIO_IN</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC GPIO inputs</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>ADC_GPIO_IN[31:0]</td>
   <td>RO</td>
   <td>0x00000000</td>
   <td>This reads auxiliary GPI pins of the ADC core</td>
 </tr>
 <tr>
   <td><strong>0x002F</strong></td>
   <td><strong>0x00BC</strong></td>
   <td><strong>REG_ADC_GPIO_OUT</strong></td>
   <td></td>
   <td></td>
   <td><strong>ADC GPIO inputs</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>ADC_GPIO_IN[31:0]</td>
   <td>RW</td>
   <td>0x00000000</td>
   <td>This controls auxiliary GPO pins of the ADC core NOT-APPLICABLE if GPIO_DISABLE is set (0x1).</td>
 </tr>
 <tr>
   <td><strong>0x0030</strong></td>
   <td><strong>0x00C0</strong></td>
   <td><strong>REG_PPS_COUNTER</strong></td>
   <td></td>
   <td></td>
   <td><strong>PPS Counter register</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[31:0]</td>
   <td>PPS_COUNTER[31:0]</td>
   <td>RO</td>
   <td>0x00000000</td>
   <td>Counts the core clock cycles (can be a device clock or interface clock) between two 1PPS pulse.</td>
 </tr>
 <tr>
   <td><strong>0x0031</strong></td>
   <td><strong>0x00C4</strong></td>
   <td><strong>REG_PPS_STATUS</strong></td>
   <td></td>
   <td></td>
   <td><strong>PPS Status register</strong></td>
 </tr>
 <tr>
   <td></td>
   <td>[0]</td>
   <td>PPS_STATUS</td>
   <td>RO</td>
   <td>0x0</td>
   <td>If this bit is asserted there is no incoming 1PPS signal. Maybe the source is out of sync or it's not active.</td>
 </tr>
</table>

#### JESD TPL (up_tpl_common)

<table width="1000">
 <tr>
   <th>Address</th>
   <th>Bits</th>
   <th>Name</th>
   <th>Type</th>
   <th>Default</th>
   <th>Description</th>
 </tr>
 <tr>
   <td>DWORD</td>
   <td>BYTE</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
 </tr>
</table>

Address	Bits	Name	Type	Default	Description
DWORD	BYTE
0x00000	0x0000	REG_TPL_CNTRL	JESD, TPL Control
[3:0]	PROFILE_SEL	RW	0x00	Selects one of the available deframer/framers from the transport layer. Valid only if PROFILE_NUM > 1.
0x00001	0x0004	REG_TPL_STATUS	JESD, TPL Status
[3:0]	PROFILE_NUM	RO	0x00	Number of supported framer/deframer profiles.
0x00010	0x0040	REG_TPL_DESCRIPTOR_1	JESD, TPL descriptor for profile
[7:0]	JESD_M	RO	0x00	Converter Count.
[15:8]	JESD_L	RO	0x00	Lane Count.
[23:16]	JESD_S	RO	0x00	Samples per Converter per Frame.
[7:0]	JESD_F	RO	0x00	Octets per Frame per Lane.
0x00011	0x0044	REG_TPL_DESCRIPTOR_2	JESD, TPL descriptor for profile
[7:0]	JESD_N	RO	0x00	Converter Resolution.
[15:8]	JESD_NP	RO	0x00	Total Number of Bits per Sample.
0x00012	0x0048	REG_*	Profile 1, similar to registers 0x00010 to 0x00011.
0x00014	0x0050	REG_*	Profile 2, similar to registers 0x00010 to 0x00011.

#### ADC Channel (axi_ad*)

<table>
 <tr>
   <th>Address</th>
   <th>Bits</th>
   <th>Name</th>
   <th>Type</th>
   <th>Default</th>
   <th>Description</th>
 </tr>
 <tr>
   <td>DWORD</td>
   <td>BYTE</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
 </tr>
</table>

Address	Bits	Name	Type	Default	Description
DWORD	BYTE
0x0000	0x0000	REG_CHAN_CNTRL	ADC Interface Control & Status
[11]	ADC_LB_OWR	RW	0x0	If set, forces ADC_DATA_SEL to 1, enabling data loopback
[10]	ADC_PN_SEL_OWR	RW	0x0	If set, forces ADC_PN_SEL to 0x9, device specific pn (e.g. ad9361) If both ADC_PN_TYPE_OWR and ADC_PN_SEL_OWR are set, they are ignored
[9]	IQCOR_ENB	RW	0x0	if set, enables IQ correction or scale correction. NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).
[8]	DCFILT_ENB	RW	0x0	if set, enables DC filter (to disable DC offset, set offset value to 0x0). NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).
[6]	FORMAT_SIGNEXT	RW	0x0	if set, enables sign extension (applicable only in 2's complement mode). The data is always sign extended to the nearest byte boundary. NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).
[5]	FORMAT_TYPE	RW	0x0	Select offset binary (0x1) or 2's complement (0x0) data type. This sets the incoming data type and is required by the post processing modules for any data conversion. NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).
[4]	FORMAT_ENABLE	RW	0x0	Enable data format conversion (see register bits above). NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).
[3]	RESERVED	RO	0x0	Reserved for backward compatibility.
[2]	RESERVED	RO	0x0	Reserved for backward compatibility.
[1]	ADC_PN_TYPE_OWR	RW	0x0	If set, forces ADC_PN_SEL to 0x1, modified pn23 If both ADC_PN_TYPE_OWR and ADC_PN_SEL_OWR are set, they are ignored
[0]	ENABLE	RW	0x0	If set, enables channel. A 0x0 to 0x1 transition transfers all the control signals to the respective channel processing module. If a channel is part of a complex signal (I/Q), even channel is the master and the odd channel is the slave. Though a single control is used, both must be individually selected.
0x0001	0x0004	REG_CHAN_STATUS	ADC Interface Control & Status
[2]	PN_ERR	RW1C	0x0	PN errors. If set, indicates spurious mismatches in sync state. This bit is cleared if OOS is set and is only indicates errors when OOS is cleared.
[1]	PN_OOS	RW1C	0x0	PN Out Of Sync. If set, indicates an OOS status. OOS is set, if 64 consecutive patterns mismatch from the expected pattern. It is cleared, when 16 consecutive patterns match the expected pattern.
[0]	OVER_RANGE	RW1C	0x0	If set, indicates over range. Note that over range is independent of the data path, it indicates an over range over a data transfer period. Software must first clear this bit before initiating a transfer and monitor afterwards.
0x0004	0x0010	REG_CHAN_CNTRL_1	ADC Interface Control & Status
[31:16]	DCFILT_OFFSET[15:0]	RW	0x0000	DC removal (if equipped) offset. This is a 2's complement number added to the incoming data to remove a known DC offset. NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).
[15:0]	DCFILT_COEFF[15:0]	RW	0x0000	DC removal filter (if equipped) coefficient. The format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).
0x0005	0x0014	REG_CHAN_CNTRL_2	ADC Interface Control & Status
[31:16]	IQCOR_COEFF_1[15:0]	RW	0x0000	IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the scale value and the format is 1.1.14 (sign, integer and fractional bits). If matrix multiplication is used, this is the channel I coefficient and the format is 1.1.14 (sign, integer and fractional bits). If SCALECORRECTION_ONLY is set, this implements the scale value correction for the current channel with the format 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).
[15:0]	IQCOR_COEFF_2[15:0]	RW	0x0000	IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the offset value and the format is 2's complement. If matrix multiplication is used, this is the channel Q coefficient and the format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).
0x0006	0x0018	REG_CHAN_CNTRL_3	ADC Interface Control & Status
[19:16]	ADC_PN_SEL[3:0]	RW	0x0	Selects the PN monitor sequence type (available only if ADC supports it). 0x0: pn9a (device specific, modified pn9) 0x1: pn23a (device specific, modified pn23) 0x4: pn7 (standard O.150) 0x5: pn15 (standard O.150) 0x6: pn23 (standard O.150) 0x7: pn31 (standard O.150) 0x9: pnX (device specific, e.g. ad9361)
[3:0]	ADC_DATA_SEL[3:0]	RW	0x0	Selects the data source to DMA. 0x0: input data (ADC) 0x1: loopback data (DAC)
0x0008	0x0020	REG_CHAN_USR_CNTRL_1	ADC Interface Control & Status
[25]	USR_DATATYPE_BE	RO	0x0	The user data type format- if set, indicates big endian (default is little endian). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
[24]	USR_DATATYPE_SIGNED	RO	0x0	The user data type format- if set, indicates signed (2's complement) data (default is unsigned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
[23:16]	USR_DATATYPE_SHIFT[7:0]	RO	0x00	The user data type format- the amount of right shift for actual samples within the total number of bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
[15:8]	USR_DATATYPE_TOTAL_BITS[7:0]	RO	0x00	The user data type format- number of total bits used for a sample. The total number of bits must be an integer multiple of 8 (byte aligned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
[7:0]	USR_DATATYPE_BITS[7:0]	RO	0x00	The user data type format- number of bits in a sample. This indicates the actual sample data bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
0x0009	0x0024	REG_CHAN_USR_CNTRL_2	ADC Interface Control & Status
[31:16]	USR_DECIMATION_M[15:0]	RW	0x0000	This holds the user decimation M value of the channel that is currently being selected on the multiplexer above. The total decimation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
[15:0]	USR_DECIMATION_N[15:0]	RW	0x0000	This holds the user decimation N value of the channel that is currently being selected on the multiplexer above. The total decimation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).
0x0010	0x0040	REG_*	Channel 1, similar to register 0x100 to 0x10f.
0x0020	0x0080	REG_*	Channel 2, similar to register 0x100 to 0x10f.
0x00F0	0x03c0	REG_*	Channel 15, similar to register 0x100 to 0x10f.



## Theory of Operation

The JESD204B transmit peripheral consists of two main components. The register map and the link processor. Both components are fully asynchronous and are clocked by independent clocks. The register map is in the ___s_axi_aclk___ clock domain, while the link processor is in the ___device_clk___ clock domain.

The register map is used to configure the operational parameters of the link processor as well as to query the current state of the link processor. The link processor itself is responsible for handling the JESD204B link layer protocol.

## Interfaces and Signals

### Register Map Configuration Interface

The register map configuration interface can be accessed through the AXI4-Lite ___S_AXI___ interface. The interface is synchronous to the ___s_axi_aclk___. The ___s_axi_aresetn___ signal is used to reset the peripheral and should be asserted during system startup until the ___s_axi_aclk___ is active and stable. De-assertion of the reset signal should by synchronous to ___s_axi_aclk___.

### JESD204B Control Signals

The ___sync___ and ___sysref___ signals corresponds to the SYNC~ and SYSREF signals of the JESD204B specification. These are signals generated externally and need to be connected to the peripheral for correct operation.

The ___sysref___ signal is optional and only required to achieve deterministic latency in subclass 1 mode operation. If the ___sysref___ signal is not connected software needs to configure the peripheral accordingly to indicate this.

When the ___sysref___ signal is used, in order to ensure correct operation, it is important that setup and hold of the external signal relative to the ___device_clk___ signal are met. Otherwise deterministic latency can not be guaranteed.

### Transceiver Interface (TX_PHYn)

For each lane the peripheral has one corresponding ___TX_PHY___ interface. These interfaces provide the pre-processed physical layer data. The TX_PHY interfaces should be connected to the down-stream physical layer transceiver peripheral.

The physical layer peripheral receiving data from these interfaces are responsible for performing the final 8b10b mapping as well as serializing the data and transmitting it on the physical CML differential high-speed serial lane.

### User Data Interface (TX_DATA)

User data is accepted on the the AXI4-Stream ___TX_DATA___ interface. The interface is a reduced AXI4-Stream interface and only features the TREADY flow control signal, but not the TVALID flow control signal. The behavior of the interface is as if the TVALID signal was always asserted. This means as soon as tx_ready is asserted a continuous stream of user data must be provided on tx_data.

<center><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_tx_tx_data_timing.png" width="500"></center>

<br></br>

After reset and during link initialization the ___tx_ready___ signal is de-asserted. As soon as the [User Data Phase](#user-data-phase-data) is entered the ___tx_ready___ will be asserted to indicate that the peripheral is now accepting and processing the data from the ___tx_data___ signal. The ___tx_ready___ signal stays asserted until the link is either deactivated or re-initialized.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/octets_mapping.png" align="right"/>

Typically the ___TX_DATA___ interface is connected to a JESD204B transport layer peripheral that provides framed and lane mapped data. The internal data path width of the peripheral is four, this means that four octets per lane are processed in parallel. When in the user data phase the peripheral expects to receive data for four octets for each lane in each beat.

This means that ___TX_DATA___ interface is 32 * ___NUM_LANES___ bits wide. With each block of consecutive 32 bits corresponding to one lane. The lowest 32 bits correspond to the first lane, while the highest 32 bits correspond to the last lane. Each lane specific 32 bit block corresponds to four octets each 8 bits wide. The temporal ordering of the octets is from LSB to MSB, this means the octet placed in the lowest 8 bits is transmitted first, the octet placed in the highest 8 bits is transmitted last.

Data corresponding to lanes that have been disabled are ignored and their value is don't care.
<br></br>


## Configuration Interface

The peripheral features a register map configuration interface that can be accessed through the AXI4-Lite __S_AXI__ port. The register map can be used to configure the peripherals operational parameters, query the current status of the device and query the features supported by the device.

### Peripheral Identification and HDL Synthesis Settings

The peripheral contains multiple registers that allow the identification of the peripheral as well as the discovery of features that were configured at HDL synthesis time. Apart from the ___SCRATCH___ register all registers in this section are read-only and write to them will be ignored.

The ___VERSION___ (___0x000___) register contains the version of the peripheral. The version determines the register map layout and general features supported by the peripheral. The version number follows [semantic versioning](http://semver.org/). Increments in the major number indicate backward incompatible changes, increments in the minor number indicate backward compatible changes, patch letter increments indicate a bug fix.

The ___PERIPHERAL_ID___ (___0x004___) register contains the value of the ___ID___ HDL configuration parameter that was set during synthesis. Its primary function is to allow to distinguish between multiple instances of the peripheral in the same design. 

The ___SCRATCH___ (___0x008___) register is a general purpose 32-bit register that can be set to an arbitrary values. Reading the register will yield the value previously written (The value will be cleared when the peripheral is reset). Its content does not affect the operation of the peripheral. It can be used by software to test whether the register map is accessible or store custom peripheral associated data.

The ___IDENTIFICATION___ (___0x00c___) register contains the value of ___"204T"___ . This value is unique to this type of peripheral and can be used to ensure that the peripheral exists at the expected location in the memory mapped IO register space.

The ___SYNTH_NUM_LANES___ (___0x010___) register contains the value of the ___NUM_LANES___ HDL configuration parameter that was set during synthesis. It corresponds to the maximum of lanes supported by the peripheral. Possible values are between ___1___ and ___32___.

The ___SYNTH_DATA_PATH_WIDTH___ (___0x014___) register contains the value of the internal data path width per lane in octets. This is how many octets are processed in parallel on each lane and affects the restrictions of possible values for certain runtime configuration registers. The value is encoded as the log2() of the data path width. Possible values are:

  * 1: Internal data path width is 2
  * 2: Internal data path width is 4
  * 3: Internal data path width is 8

### Interrupt Handling

Interrupt processing is handled by three closely related registers. All three registers follow the same layout, each bit in the register corresponds to one particular interrupt.

When an interrupt event occurs it is recorded in the ___IRQ_SOURCE___ (___0x088___) register. For a recorded interrupt event the corresponding bit is set to 1. If an interrupt event occurs while the bit is already set to 1 it will stay set to 1.

The ___IRQ_ENABLE___ (___0x080___) register controls how recorded interrupt events propagate. An interrupt is considered to be enabled if the corresponding bit in the ___IRQ_ENABLE___ register is set to 1, it is considered to be disabled if the bit is set to 0.

Disabling an interrupt will not prevent it from being recorded, but only its propagation. This means if an interrupt event was previously recorded while the interrupt was disabled and the interrupt is being enabled the interrupt event will then propagate.

An interrupt event that has been recorded and is enabled propagates to the ___IRQ_PENDING___ (___0x084___) register. The corresponding bit for such an interrupt will read as 1. Disabled or interrupts for which no events have been recorded will read as 0. Also if at least one interrupt has been recorded and is enabled the external ___irq___ signal will be asserted to signal the IRQ event to the upstream IRQ controller.

A recorded interrupt event can be cleared (or acknowledged) by writing a 1 to the corresponding bit to either the ___IRQ_SOURCE___ or ___IRQ_PENDING___ register. It is possible to clear multiple interrupt events at the same time by setting multiple bits in a single write operation.

For more details regarding interrupt operation see the [interrupts section](#interrupts) of this document.

### Link Control

The ___LINK_DISABLE___ (___0x0c0___) register is used to control the link state and switch between enabled and disabled. While the link is disabled its state machine will remain in reset and it will not react to any external event like the ___SYSREF___ or ___SYNC~___ signals.

Writing a 0 to the ___LINK_DISABLE___ register will enable the link. While the link state is changing from disabled to enabled it will go through a short initialization procedure, which will take a few clock cycles. To check whether the initialization procedure has completed and the link is fully operational the ___LINK_STATE___ (___0x0c4___) register can be checked. This register will contain a 1 when the link is fully enabled and will contain a 0 while it is disabled or going through the initialization procedure.

Writing a 1 to the ___LINK_DISABLE___ register will immediately disable the link.

The ___EXTERNAL_RESET___ ( ___[1]___ ) bit in the ___LINK_STATE___ register indicates whether the external link reset signal is asserted (___1___) or de-asserted (___0___). When the external link reset is asserted the link is disabled regardless of the setting of ___LINK_DISABLE___. The external link reset is controlled by the fabric and might be asserted if the link clock is not stable yet.

### Multi-link Control

A multi-link is a link where multiple converter devices are connected to a single logic device (FPGA). All links involved in a multi-link are synchronous and established at the same time. For a TX link, this means that the FPGA receives multiple SYNC signals, one for each link. 

The ___MULTI_LINK_DISABLE___ register allows activating or deactivating each ___SYNC~___ lines independently. This is useful when depending on the use case profile some converter devices are supposed to be disabled.

### Link Configuration

The link configuration registers control certain aspects of the runtime behavior of the peripheral. Since the JESD204B standard does now allow changes to link configuration while the link is active the link configuration registers can only be modified while the link is disabled. As soon as it is enabled the configuration registers turn read-only and any writes to them will be ignored.

The ___LANES_DISABLE___ (___0x200___) register allows to disable individual lanes. Each bit in the register corresponds to a particular lane and indicates whether that lane is enabled or disabled. Bit 0 corresponds to the first lane, bit 1 to the second lane and so on. A value of 0 for a specific bit means the corresponding lane is enabled, a value of 1 means the lane is disabled. A disabled lane will not transmit any data when the link is otherwise active. By default, all lanes are enabled.

The ___LINK_CONF0___ register configures the octets-per-frame and frames-per-multi-frame settings of the link. The ___OCTETS_PER_FRAME___ ( ___[18:16]___ ) field should be set to the number of octets-per-frame minus 1 (F - 1). The ___OCTETS_PER_MULTIFRAME___ ( ___[7:0]___ ) field should be set to the number of octets-per-frame multiplied by the number of frames-per-multi-frame minus 1 (FxK - 1). For correct operation FxK must be a multiple of 4.

The ___LINK_CONF1___ register controls the optional link level processing stages. The ___SCRAMBLER_DISABLE___ ( ___[0]___ ) bit controls whether scrambling of the transmitted user data is enabled or disabled. A value of 0 enables scrambling and a value of 1 disables it. The ___CHAR_REPLACEMENT_DISABLE___ ( ___[1]___ ) bit controls whether alignment character replacement is performed or not. A value of 0 enables character replacement and a value of 1 disables it. For correct operation, character replacement must be disabled when scrambling is disabled otherwise undefined behavior might occur.

Both the transmitter as well as receiver device on the JESD204B link need to be configured with the same settings for scrambling/descrambling and character replacement for correct operation.

It is recommended to leave both scrambling as well as alignment character replacement enabled during normal operation and only disable it for debugging or testing purposes.

The ___LINK_CONF2___ ( ___0x240___ ) register contains configuration data that affects the transitions of the [link state machine](#link-state-machine). If the ___CONTINUOUS_CGS___ ( ___[0]___ ) bit is set the state machine will remain in the CGS phase indefinitely and send repeated [K control character](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#control-characters). If the ___CONTINUOUS_ILAS___ ( ___[1]___ ) bit is set the state machine will remain in the ILAS phase indefinitely and send repeated ILAS sequences. If the ___SKIP_ILAS___ ( ___[2]___ ) bit is set the state machine will directly transition to the DATA phase from the CGS phase without going through the ILAS phase.

The ___LINK_CONF3___ ( ___0x244___ ) register configures the duration of the ILAS sequence in number of multi-frames. Its value is equal to the number of multi-frames minus one. In the current iteration of the peripheral, this register is read-only and the ILAS will always last for four multi-frames.

### ILAS Configuration Data

The ILAS configuration data registers contain the configuration data that is sent during the ILAS phase. Similar to the link configuration registers, the ILAS configuration data registers can only be modified while the link is disabled and turn read-only as soon as it is enabled.

For each lane there is a set of four registers (___LANEn_ILAS0___, ___LANEn_ILAS1___, ___LANEn_ILAS2___, ___LANEn_ILAS3___) that allow access to the 14 configuration data octets. Aside from the ___LID___ and ___FCHK___ fields all fields for each of the lanes map to the same internal storage. This means only the ___LID___ and ___FCHK___ fields can be configured with per-lane configuration data, all other fields must be set to the same value for all lanes.

### SYSREF Handling

The external SYSREF signal is used to align the internal local multiframe clocks (LMFC) between multiple devices on the same link.

The ___SYSREF_CONF___ (___0x100___) register controls the behavior of the SYSREF capture circuitry. Setting the ___SYSREF_DISABLE___ ( ___[0]___ ) bit to 1 disables the SYSREF handling. All external SYSREF events are ignored and the LMFC is generated internally. For Subclass 1 operation SYSREF handling should be enabled and for Subclass 0 operation it should be disabled.

The ___SYSREF_LMFC_OFFSET___ (___0x104___) register allows modifying the offset between the SYSREF rising edge and the rising edge of the LMFC.

For optimal operation, it is recommended that all device on a JESD204 link should be configured in a way so that the total offset between 

The value of the ___SYSREF_LMFC_OFFSET___ register must be set to a value smaller than the configured number of octets-per-multiframe (___OCTETS_PER_MULTIFRAME___), otherwise undefined behavior might occur.

The ___SYSREF_STATUS___ (___0x108___) register allows monitoring the status of the SYSREF signals. ___SYSREF_DETECTED___ ( ___[0]___ ) bit indicates that the peripheral as observed a SYSREF event. The ___SYSREF_ALIGNMENT_ERROR___ ( ___[1]___ ) bit indicates that a SYSREF event has been observed which was unaligned, in regards to the LMFC period, to a previously recorded SYSREF event.

All bits in the ___SYSREF_STATUS___ register are write-to-clear. All bits will also be cleared when the link is disabled.

Note that the ___SYSREF_STATUS___ register will not record any events if SYSREF operation is disabled or the JESD204 link is disabled.

### Link Status

All link status registers are read-only. While the link is disabled some of the link status registers might contain bogus values. Their content should be ignored until the link is fully enabled.

The ___STATUS_STATE___ ( ___[1:0]___ ) field of the ___LINK_STATUS___ (___0x280___) register indicates the state of the [link state machine](#link-state-machine). Possible values are:

  * 0: WAIT phase
  * 1: CGS phase
  * 2: ILAS phase
  * 3: DATA phase

The ___STATUS_SYNC___ ( ___[4]___ ) field represents the raw state of the external SYNC~ and can be used to monitor whether the JESD204B converter device has requested link synchronization.

### Manual Synchronization Request

The ___MANUAL_SYNC_REQUEST___ (___0x248___) register can be used to transition the link state from the WAIT phase to the CGS phase in the absence of an external synchronization request. This is can be useful during testing when the peripheral is not connected to a JESD204B receiver device, but for example to a signal analyzer.

Writing a 1 to this register will trigger a manual synchronization request. Writing the register while the link is disabled or writing a 0 to the register has no effect. The register is self-clearing and reading it will always return 0.

### Clock Monitor

The ___LINK_CLK_FREQ___ (___0x0c8___) register allows to determine the clock rate of the device clock (___device_clk___) relative to the AXI interface clock (___s_axi_aclk___). This can be used to verify that the device clock is running at the expected rate. 

The number is represented as unsigned 16.16 format. Assuming a 100MHz processor clock this corresponds to a resolution of 1.523kHz per LSB. A raw value of 0 indicates that the link clock is currently not active.

### Interrupts

#### Link State Machine

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_tx_state_machine.png" height="500" align="right"/>

The peripheral can be in one of four main operating phases: WAIT, CGS, ILAS or DATA. Upon reset the peripheral starts in the WAIT phase. The CGS and ILAS phases are used during the initialization of the JESD204B link. The DATA phase is used during normal operation when user data is transmitted across the JESD204B link.

### Wait Phase (WAIT)

The WAIT phase is the default state entered during reset. While disabled the peripheral will stay in the WAIT phase. When enabled the peripheral will stay in the WAIT phase until a synchronization request is received.

A synchronization request can either be generated manually through the register map configuration interface or by one of the JESD204B receivers by asserting the ___SYNC~___ signal. Once a synchronization request is received the peripheral transitions to the CGS phase.

During the WAIT phase the peripheral will continuously transmit [K control character](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#control-characters) on each of the ___TX_PHYn___ interfaces.

If at any point the peripheral is disabled it will automatically transition back to the WAIT state.

Lanes that have been disabled in the register map configuration interface will behave as if the link was in the WAIT state regardless of the actual state.

### Code Group Synchronization Phase (CGS)

During the CGS phase the peripheral will continuously transmit [K control character](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#control-characters) on each of the ___TX_PHYn___ interfaces.

The peripheral will stay in the CGS phase until all of following conditions are satisfied:
  * The synchronization request is de-asserted
  * The CGS phase has lasted for at least the configured minimum CGS duration (1 frame + 9 octets by default).
  * The end of a multi-frame is reached (This means the next phase will start at the beginning of a multi-frame).
  * The SYSREF signal has been captured and the LMFC is properly aligned.

If the peripheral is configured for continuous CGS operation it will stay in the CGS phase indefinitely regardless of whether the above conditions are met or not.

By default the peripheral will transition to the ILAS phase at the end of the CGS phase. If the core is configured to skip the ILAS phase it will instead directly transition to the DATA phase.

### Initial Lane Alignment Sequence Phase (ILAS)

During the ILAS phase the peripheral transmits the initial lane alignment sequence. The transmitted ILAS consists of four multi-frames. The first octet of each multi-frame is the [R control character](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#control-characters) and the last octet of each multi-frame is the [A control character](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#control-characters).

During the second multi-frame the link configuration data is transmitted from the 3rd to 16th octet. The second octet of the second multi-frame is the [Q control character](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#control-characters) to indicate that this multi-frame carries configuration data. The ILAS configuration data sequence can be programmed through the register map configuration interface.

All other octets of the ILAS sequence will contain the numerical value corresponding to the position of the octet in the ILAS sequence (E.g. the fifth octet of the first multi-frame contains the value 4).

<center><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_ilas_sequence.png" width="700" ></center>

By default the ILAS is transmitted for a duration of 4 multi-frames. After the last ILAS multi-frame the peripheral switches to the DATA phase.

If the peripheral is configured for continuous ILAS operation it will instead remain in the ILAS phase indefinitely. In continuous ILAS mode the peripheral will transition back to the first multi-frame of the ILAS sequence after the last multi-frame has been transmitted.

In accordance with the JESD204B standard the data transmitted during the ILAS phase is not scrambled regardless of whether scrambling is enabled or not.

### User Data Phase (DATA)

The DATA phase is the main operating mode of the peripheral. In this phase it will receive transport layer data at the ___TX_DATA___ port, split it onto the corresponding lanes and perform per-lane processing of the data according to the peripherals configuration. When the peripheral enters the DATA phase the ___ready___ signal of the ___TX_DATA___ will be asserted to indicate that transport layer data is now accepted.

By default the data transmitted on each lane will be scrambled. Scrambling can optionally be disabled via the register map configuration interface. Scrambling is enabled or disabled for all lanes equally.

Scrambling reduces data-dependent effects, which can affect both the analog performance of the data converter as well as the bit-error rate of JESD204B serial link, therefore it is highly recommended to enable scrambling.

The peripheral also performs per-lane alignment character replacement. Alignment character replacement will replace under certain predictable conditions (i.e. the receiver can recover the replaced character) the last octet in a frame or multi-frame. Replaced characters at the end of a frame, that is also the end of a multi-frame, are replaced by the [A control character](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#control-characters). Replaced characters at the end of a frame, that is not the end of a multi-frame, are replaced by the [F control character](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#control-characters). Alignment characters can be used by the receiver to ensure proper frame and lane alignment.

Alignment character replacement can optionally be disabled via the register map configuration interface. Alignment character replacement is enabled or disabled for all lanes equally. Alignment character replacement is only available when scrambling is enabled and must be disabled when scrambling is disabled, otherwise undefined behavior might occur.

Data on the ___TX_DATA___ port corresponding to a disabled lane is ignored.

#### Diagnostics

#### Software Support

<p style="background-color: orange;"> To ensure correct operation it is highly recommended to use the Analog Devices provided JESD204B software packages for interfacing the peripheral. Analog Devices is not able to provide support in case issues arise from using custom low-level software for interfacing the peripheral.
</p>

  * [[:resources:tools-software:linux-drivers:jesd204:axi_jesd204_tx|JESD204B Transmit Linux Driver Support]]

#### Restrictions

During the design of the peripheral the deliberate decision was made to support only a subset of the features mandated by the JESD204B standard for transmitter logic devices. The reasoning here is that the peripheral has been designed to interface to Analog Devices JESD204B DAC converter devices and features that are either not required or not supported by those converter devices would otherwise lie dormant in peripheral and never be used. Instead the decision was made to not implement those unneeded features even when the JESD204B standard requires them for general purpose JESD204B transmitter logic devices. As Analog Devices DAC converter devices with new requirements are released the peripheral will be adjusted accordingly.

This approach allows for a leaner design using less resources, allowing for lower pipeline latency and a higher maximum device clock frequency.

The following lists where the peripheral deviates from the standard:

  * No subclass 2 support. JESD204B subclass 2 has due to its implementation details restricted applicability and is seldom a viable option for a modern high-speed data converter system. To achieve deterministic latency it is recommend to use subclass 1 mode.
  * Reduced number of octets-per-frame settings. The JESD204B standard allows for any value between 1 and 256 to be used for the number of octets-per-frame. The following values are supported by the peripheral: 1, 2, 4 and 8.
  * Reduced number of frames-per-multi-frame settings. The following values are supported by the peripheral: 1-32, with the additional requirement that F*K is a multiple of 4. In addition F*K needs to be in the range of 4-256.
  * No support for alignment character replacement when scrambling is disabled.


__[Return to JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd201b-interface-framework)__

__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

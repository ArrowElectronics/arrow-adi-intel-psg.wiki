# JESD204B Link Transmit Peripheral

The Analog Devices JESD204B Link Transmit Peripheral implements the link layer handling of a JESD204B transmit logic device. This includes handling of the SYSREF and SYNC~ and controlling the [link state machine](#link-state-machine) accordingly as well as performing per lane scrambling and character replacement.

To form a complete JESD204B transmit logic device it has to be combined with a [PHY layer](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework#physical-layer) and [transport layer](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework#transport-layer) peripheral.

## Features

  * Subclass 0 and Subclass 1 support
  * Deterministic Latency (for Subclass 1 operation)
  * Runtime re-configurability through memory-mapped register interface (AXI4)
  * Interrupts for event notification
  * Diagnostics
  * Max Lanerate: 15 Gbps
  * Low Latency
  * Independent per lane enable/disable

## Files

| Name | Description |
| --- | --- |
| axi_jesd204_tx.v | Verilog dource for the peripheral |
|axi_jesd204_tx_ip.tcl | TCL script to generate the Vivado IP-integrator project for the peripheral |

## Block Diagram

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/axi_jesd204_tx.png" width="900" />

<br></br>

| Name | Description | Default |
| --- | --- |:---:|
| ___ID___ | Instance identification number. | 0 |
| ___NUM_LANES___ | Maximum number of lanes supported by the peripheral. | 1 |
| ___NUM_LINKS___ | Maximum number of links supported by the peripheral. | 1 |

<br></br>

## Signal and Interface Pins

| Name | Type | Description |
| --- | --- | --- |
| ___s_axi_aclk___ | Clock | All __S_AXI__ signals and __irq__ are synchronous to this clock. |
| ___s_axi_aresetn___ | Synchronous active low reset | Resets the internal state of the peripheral. |
| ___S_AXI___ | AXI4-Lite bus slave | Memory mapped AXI-lite bus that provides access to modules register map. |
| ___irq___ | Level-High Interrupt | Interrupt output of the module. Is asserted when at least one of the modules interrupt is pending and enabled. |
| ___device_clk___ | Clock | [Device clock](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-glossary#clocks) for the JESD204B interface. Must be line clock / 40 for correct operation. |
| ___TX_DATA___ | AXI4-Streaming interface | Transmit data. |
| ___sync[m-1:0]___ | Input | The m-th JESD204B SYNC~ (or SYNC_N) signal. (__0 \<\= n \< NUM_LINKS__) |
| ___sysref___ | Input | JESD204B SYSREF signal. |
| ___TX_PHYn___ | JESD204B transmit PHY interface | n-th lane of the JESD204B interface (__0 \<\= n < NUM_LANES__). |

<br></br>

## Register Map

| Address | Bits | Name | Type | Reset Value | Description |
| --- | --- | --- | --- | --- | --- |
| __0x000__ | | __VERSION__ | __RO__ | __0x00010061__ | __Version of the peripheral. Follows [semantic versioning](http://semver.org/). Current version 1.00.a.__ |
|  |  [31:16]| VERSION_MAJOR | RO | 0x0001 |
|  |   [15:8]| VERSION_MINOR | RO| 0x00 |
|  |    [7:0]| VERSION_PATCH | RO | 0x61 |
| __0x004__ | | __PERIPHERAL_ID__ | __RO__ | __0x????????__ | __Value of the __ID__ configuration parameter.__ |
| __0x008__ | | __SCRATCH__ | __RW__ | __0x00000000__ | __Scratch register.__ |
| __0x00c__ | | __IDENTIFICATION__ | __RO__ | __0x32303454__ | __Peripheral identification ('2', '0', '4', 'T').__ |
| __0x010__ | | __SYNTH_NUM_LANES__ | __RO__ | __0x????????__ | __Number of supported lanes.__ |
| __0x014__ | | __SYNTH_DATA_PATH_WIDTH__ | __RO__ | __0x00000002__ | __Internal data path width in octets.__ |
| __0x018__ | | __SYNTH_REG_1__ | __RO__ | __0x????????__ | __Core description register.__ |
|  |  [31:8]| Reserved | RO | 0x0000 |
|  |  [ 7:0]| NUM_LINKS | RO | 0x?? | Maximum supported links |
| __0x080__ | | __IRQ_ENABLE__ | __RW__ | __0x00000000__ | __Interrupt enable.__ |
| __0x084__ | | __IRQ_PENDING__ | __RW1C-V__ | __0x00000000__ | __Pending and enabled interrupts.__ |
| __0x088__ | | __IRQ_SOURCE__ | __RW1C-V__ | __0x00000000__ | __Pending interrupts.__ |
| __0x0c0__ | | __LINK_DISABLE__ | __RW__ | __0x00000001__ | __JESD204B link disable.__ |
|  |   [31:1]| Reserved | RO | 0x00 | |
|  |      [0]| LINK_DISABLE | RW | 0x1 | 0 = Enable link, 1 = Disable link. |
| __0x0c4__ | | __LINK_STATE__ | __RW-V__ | __0x00000001__ | __JESD204B link state.__ |
|  |   [31:2]| Reserved | RO | 0x00 | |
|  |      [1]| EXTERNAL_RESET | RO | 0x? | 0 = External reset de-asserted, 1 = External reset asserted. |
|  |      [0]| LINK_STATE | RW-V | 0x1 | 0 = Link enabled, 1 = Link disabled. |
| __0x0c8__ | | __LINK_CLK_FREQ__ | __RO-V__ | __0x????????__ | __Ratio of the _device_clk_ frequency relative to the _s_axi_aclk_. Format is 16.16.__ |
| __0x100__ | | __SYSREF_CONF__ | __RW__ | __0x00000000__ | __SYSREF configuration__ |
|  |   [31:1]| Reserved | RO | 0x00 | |
|  |      [0]| SYSREF_DISABLE | RW | 0x0 | Enable/Disable SYSREF handling. |
| __0x104__ | | __SYSREF_LMFC_OFFSET__ | __RW__ | __0x00000000__ | __SYSREF LMFC offset__ |
|  |  [31:10]| Reserved | RO | 0x00 | |
|  |    [9:0]| SYSREF_LMFC_OFFSET | RW | 0x00 | Offset between SYSREF event and internal LMFC event in octets. |
| __0x108__ | |__SYSREF_STATUS__ | __RW1C-V__ | __0x00000000__ | __SYSREF status__ |
|  |   [31:2]| Reserved | RO | 0x00 | |
|  |      [1]| SYSREF_ALIGNMENT_ERROR | RW1C-V| 0x0 | Indicates that an external SYSREF event has been observed that was unaligned to a previously observed event. |
|  |      [0]| SYSREF_DETECTED | RW1C-V| 0x0 | Indicates that an external SYSREF event has been observed. |
| __0x200__ | |__LANES_DISABLE__ | __RW__ | __0x00000000__ | __Enabled/Disabled lanes.__ |
|  |      [n]| LANE_DISABLEn | RW | 0x0 | Enable/Disable n-th lane (0 = enabled, 1 = disabled). |
|  |      ...| | | | |
|  |      [1]| LANE_DISABLE1 | RW | 0x0 | Enable/Disable second lane (0 = enabled, 1 = disabled). |
|  |      [0]| LANE_DISABLE0 | RW | 0x0 | Enable/Disable first lane (0 = enabled, 1 = disabled). |
| __0x210__ | |__LINK_CONF0__ | __RW__ | __0x00000003__ | __JESD204B link configuration.__ |
|  |  [31:19]| Reserved | RO | 0x00 | |
|  |  [18:16]| OCTETS_PER_FRAME | RW | 0x00 | Number of octets per frame - 1 (__F__). |
|  |   [15:8]| Reserved | RO | 0x00 | |
|  |    [8:0]| OCTETS_PER_MULTIFRAME | RW | 0x03 | Number of octets per multi-frame - 1 (__K__ x __F__). |
| __0x214__ | |__LINK_CONF1__ | __RW__ | __0x00000000__ | __JESD204B link configuration.__ |
|  |   [31:2]| Reserved | RO | 0x0 | |
|  |      [1]| CHAR_REPLACEMENT_DISABLE | RW | 0x0 | Enable/Disable user data alignment character replacement (0 = enabled, 1 = disabled). |
|  |      [0]| SCRAMBLER_DISABLE | RW | 0x0 | Enable/Disable user data scrambling (0 = enabled, 1 = disabled). |
| __0x218__ | |__MULTI_LINK_DISABLE__ | __RW__ | __0x00000000__ | __Enable/Disable links in case of a multi-link architecture.__ |
|  |      [n]| LINK_DISABLEn | RW | 0x0 | Enable/Disable n-th link (0 = enabled, 1 = disabled). |
|  |      ...| | | | |
|  |      [1]| LINK_DISABLE1 | RW | 0x0 | Enable/Disable second link (0 = enabled, 1 = disabled). |
|  |      [0]| LINK_DISABLE0 | RW | 0x0 | Enable/Disable first link (0 = enabled, 1 = disabled). |
| __0x240__ | |__LINK_CONF2__ | __RW__ | __0x00000000__ | __JESD204B link configuration.__ |
|  |   [31:3]| Reserved | RO | 0x0 | |
|  |      [2]| SKIP_ILAS | RW | 0x0 | Skip ILAS sequence during link startup. |
|  |      [1]| CONTINUOUS_ILAS | RW | 0x0 | Continuously transmit ILAS sequence. |
|  |      [0]| CONTINUOUS_CGS | RW | 0x0 | Continuously transmit CGS sequence. |
| __0x244__ | |__LINK_CONF3__ | __RO__ | __0x00000003__ | __JESD204B link configuration.__ |
|  |   [31:8]| Reserved | RO | 0x0 | |
|  |    [7:0]| MFRAMES_PER_ILAS | RO | 0x03 | Number of multi-frames in the ILAS sequence - 1. |
| __0x248__ | |__MANUAL_SYNC_REQUEST__ | __W1S__ | __0x00000000__ | __Manual synchronization request.__ |
|  |   [31:1]| Reserved | RO | 0x0 | 
|  |      [0]| MANUAL_SYNC_REQUEST | W1S | 0x0 | Trigger manual synchronization request. |
| __0x280__ | |__LINK_STATUS__ | __RO-V__ | __0x00000000__ | __JESD204B link status.__ |
|  |   [31:12]| Reserved | RO | 0x00 | |
|  |   [11:4]| STATUS_SYNC | RO-V | 0x?? | Raw state of the external SYNC~ signals. |
|  |    [3:2]| Reserved | RO | 0x00 | | 
|  |    [1:0]| STATUS_STATE | RO-V | 0x00 | State of the [link state machine](#link_state_machine). (0 = WAIT, 1 = CGS, 2 = ILAS, 3 = DATA) |
| __0x310 + (0x20 * n)__ | |__LANEn_ILAS0__ | __RW__ | __0x00000000__ | __ILAS config data for the n-th lane.__ |
|  |  [31:28]| Reserved | RO | 0x0 | |
|  |  [27:24]| BID | RW | 0x0 | BID (Bank ID) field of the ILAS config sequence.  |
|  |  [23:16]| DID | RW | 0x00 | DID (Device ID) field of the ILAS config sequence. |
|  |   [15:0]| Reserved | RO | 0x0000 | |
| __0x314 + (0x20 * n)__ | |__LANEn_ILAS1__ | __RW__ | __0x00000000__ | __ILAS config data for the n-th lane.__ |
|  |  [31:29]| Reserved | RO | 0x00 | |
|  |  [28:24]| K | RW | 0x00 | K (Frames per multi-frame) field of the ILAS config sequence. |
|  |  [23:16]| F | RW | 0x00 | F (Octets per frame) field of the ILAS config sequence. |
|  |     [15]| SCR | RW | 0x00 | SCR (Scrambling enabled) field of the ILAS config sequence. |
|  |  [14:13]| Reserved | RO | 0x0 | |
|  |   [12:8]| L | RW | 0x00 | L (Number of lanes) field of the ILAS config sequence. |
|  |    [7:5]| Reserved | RO | 0x0 | |
|  |    [4:0]| LID | RW | 0x00 | LID (Lane ID) field of the ILAS config sequence |
| __0x318 + (0x20 * n)__ | |__LANEn_ILAS2__ | __RW__ | __0x00000000__ | __ILAS config data for the n-th lane.__ |
|  |  [31:29]| JESDV | RW | 0x0 | JESDV (JESD204 version) field of the ILAS config sequence. |
|  |  [28:24]| S | RW | 0x00 | S (Samples per frame) field of the ILAS config sequence. |
|  |  [23:21]| SUBCLASSV | RW | 0x0 | SUBCLASSV (JESD204B subclass) field of the ILAS config sequence. |
|  |  [20:16]| NP | RW | 0x00 | N' (Total number of bits per sample) field of the ILAS config sequence. |
|  |  [15:14]| CS | RW | 0x0 | CS (Control bits per sample) field of the ILAS config sequence. |
|  |     [13]| Reserved | RO | 0x0 |
|  |   [12:8]| N | RW | 0x00 | N (Converter resolution) field of the ILAS config sequence. |
|  |    [7:0]| M | RW | 0x00 | M (Number of converters) field of the ILAS config sequence. |
| __0x31C + (0x20 * n)__ | |__LANEn_ILAS3__ | __RW__ | __0x00000000__ | __ILAS config data for the n-th lane.__ |
|  |  [31:24]| FCHK | RW | 0x00 | FCHK (Checksum) field of the ILAS config sequence. |
|  |   [23:8]| Reserved | RO | 0x0 | |
|  |      [7]| HD | RW | 0x0 | HD (High-density) field of the ILAS config sequence. |
|  |    [6:5]| Reserved | RO | 0x0 | |
|  |    [4:0]| CF | RO | 0x00 | CF (control words per frame) field of the ILAS config sequence. |


| Access Type | Name | Description |
| -------- | --- | --- |
| RO | Read-only | Reads will return the current register value. Writes have no effect. |
| RW | Read-write | Reads will return the current register value. Writes will change the current register value. |
| RW1C | Write-1-to-clear | Reads will return the current register value. Writing the register will clear those bits of the register which were set to 1 in the value written. |
| V | Volatile | The V suffix indicates that the register is volatile and its content might change without software interaction. The value of registers without the volatile designation will change without an explicit write done by software. |

<br></br>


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

<p align="center"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_tx_tx_data_timing.png" width="500"></p>

<br></br>

After reset and during link initialization the ___tx_ready___ signal is de-asserted. As soon as the [User Data Phase](#user-data-phase-data) is entered the ___tx_ready___ will be asserted to indicate that the peripheral is now accepting and processing the data from the ___tx_data___ signal. The ___tx_ready___ signal stays asserted until the link is either deactivated or re-initialized.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/octets_mapping.png" align="right" width="250"/>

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

## Link State Machine

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_tx_state_machine.png" width="250" align="right"/>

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

<p align="center"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/jesd204_ilas_sequence.png" width="700" ></p>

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

  * [JESD204B Transmit Linux Driver Support](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/linux-drivers-axi_jesd204_tx)

#### Restrictions

During the design of the peripheral the deliberate decision was made to support only a subset of the features mandated by the JESD204B standard for transmitter logic devices. The reasoning here is that the peripheral has been designed to interface to Analog Devices JESD204B DAC converter devices and features that are either not required or not supported by those converter devices would otherwise lie dormant in peripheral and never be used. Instead the decision was made to not implement those unneeded features even when the JESD204B standard requires them for general purpose JESD204B transmitter logic devices. As Analog Devices DAC converter devices with new requirements are released the peripheral will be adjusted accordingly.

This approach allows for a leaner design using less resources, allowing for lower pipeline latency and a higher maximum device clock frequency.

The following lists where the peripheral deviates from the standard:

  * No subclass 2 support. JESD204B subclass 2 has due to its implementation details restricted applicability and is seldom a viable option for a modern high-speed data converter system. To achieve deterministic latency it is recommend to use subclass 1 mode.
  * Reduced number of octets-per-frame settings. The JESD204B standard allows for any value between 1 and 256 to be used for the number of octets-per-frame. The following values are supported by the peripheral: 1, 2, 4 and 8.
  * Reduced number of frames-per-multi-frame settings. The following values are supported by the peripheral: 1-32, with the additional requirement that F*K is a multiple of 4. In addition F*K needs to be in the range of 4-256.
  * No support for alignment character replacement when scrambling is disabled.

### Supported Devices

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
  * [AD9371](http://www.analog.com/AD9371)

### Technical Support

Analog Devices will provide limited online support for anyone using the core with Analog Devices components (ADC, DAC, Clock, etc) via the [EngineerZone](https://ez.analog.com/community/fpga) under the GPL license. If you would like deterministic support when using this core with an ADI component, please investigate a commercial license. Using a non-ADI JESD204 device with this core is possible under the GPL, but Analog Devices will not help with issues you may
encounter.

__[Return to JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework)__

__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

<br>  

|||
| --- | --- |
|Information from this site was obtained from |<a href="https://wiki.analog.com/resources/fpga/peripherals/jesd204/axi_jesd204_tx"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/>|

# AXI_ADXCVR

The AXI_ADXCVR is a transceiver core used to implement a JESD204B device link. The core itself does NOT instantiate any transceiver primitives, but is expected to be interfaced with the [UTIL_ADXCVR](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/util_adxcvr) core. A single AXI_ADXCVR core must interface with a JESD204B device. The pair may have multiple links per interface, but all the interface parameters must be identical. The core allows transceiver sharing across asymmetrical and multiple links across the receive and transmit pairs.

## Features

  * A simple SW interface, software is only expected to bring the core out of reset and monitor the status. The transceiver initialization sequence walk through is fully handled by the HDL.
  * Transceiver sharing is supported with the Avalon Interface active.
  * Statistical 2D EyeQ fully implemented in HDL.
  * Supports up to 16 transceiver lanes per link.

### Parameters

| Name | Description | Default Value|
| --- | --- |:---:|
| ___ID___ | Instance identification number, if more than one instance is used. | 0 |
| ___NUM_OF_LANES___ | The number of lanes (primitives) used in this link. | 8 |
| ___XCVR_TYPE___ | Define the current GT type, GTXE2(0), GTHE3(1), GTHE4(2). | 0 |
| ___TX_OR_RX_N___ | If set (0x1), configures the link in transmit mode, otherwise receive. | 0 |
| ___QPLL_ENABLE___ | If set (0x1), configures the link to use QPLL on QUAD basis. If multiple links are sharing the same transceiver, only one of them may enable the QPLL. | 1 |

### Interface


| Interface | Pin | Type | Description |
| --- | --- | --- | --- |
| ___axi_clk___ | ___axi_clk___ | Input | The CPU clock (assumed to be 100MHz), must be same as the DRP clock. | 
| ___axi_aresetn___ | ___axi_aresetn___ | Input | The CPU reset (internally used asynchronous to the axi_clk). | 
| ___up_status___ | ___up_status___ | Output | If set, indicates that the link is up and active. The same information is read on the register bit (see below). This signal may be connected to the JESD204B IP reset done input. | 
| ___s_axi___ | Slave-AXI | IO | The programmable interface, must be connected to a CPU master. | 
| ___m_axi___ | Master-AXI | IO | The Eye-Scan DMA interface, must be connected to a memory slave. This interface is available only if parameter TX_OR_RX_N is set to 0x0. | 
| ___up_cm\_\*___ | Common-DRP | IO | The common DRP interface, must be connected to the equivalent DRP ports of UTIL_ADXCVR. This is a QUAD interface, shared by four transceiver lanes. This interface is available only if parameter QPLL_ENABLE is set to 0x1. | 
| ___up_ch\_\*___ | Channel-DRP | IO | The channel DRP interface, must be connected to the equivalent DRP ports of UTIL_ADXCVR. This is a channel interface, one per each transceiver lane. | 
| ___up_es\_\*___ | Eye-Scan-DRP | IO | The Eye-Scan DRP interface, must be connected to the equivalent DRP ports of UTIL_ADXCVR. This is a channel interface, one per each transceiver lane. This interface is available only if parameter TX_OR_RX_N is set to 0x0. | 

### Register Map

|Address | |Bits |Name |Type |Description |
| --- | --- | --- | --- | --- | --- |
|DWORD |BYTE | | | | |
|__0x0000__ |__0x0000__ | |__REG_VERSION__ | |__Version Register__ |
| | |[31:0] |VERSION[31:0] |RO |Version number. |
|__0x0001__ |__0x0004__ | |__REG_ID__ | |__Instance Identification Register__ |
| | |[31:0] |ID[31:0] |RO |Instance identifier number. |
|__0x0002__ |__0x0008__ | | __REG_SCRATCH__ | |__Scratch (GP R/W) Register__ |
| | |[31:0] |SCRATCH[31:0] |RW |Scratch register. |
|__0x0004__ |__0x0010__ | | __REG_RESETN__ | |__Reset Control Register__ |
| | |[0] |RESETN |RW | If clear, link is held in reset, set this bit to 0x1 to activate link. Note that the reference clock and DRP clock must be active before setting this bit. |
|__0x0005__ |__0x0014__ | | __REG_STATUS__ |  | __Status Reporting Register__ |
| | |[0] |STATUS |RO | After setting the RESETN bit above, wait for this bit to set. If set, indicates successful link activation. |
|__0x0008__ |__0x0020__ | | __REG_CONTROL__ | |__Transceiver Control Register__ |
| | |[12] |LPM_DFE_N |RW | Transceiver primitive control, refer Xilinx documentation. |
| | |[10:8] |RATE[2:0] |RW | Transceiver primitive control, refer Xilinx documentation. |
| | |[5:4] |SYSCLK_SEL[1:0] |RW | Transceiver primitive control, refer Xilinx documentation. It controls the [RX/TX]SYSCLKSEL for 7 Series devices and [RX/TX]PLLCLKSEL and also[RX/TX]SYSCLKSEL for Ultrascale(+) devices. |
| | |[2:0] |OUTCLK_SEL[2:0] |RW | Transceiver primitive control, refer Xilinx documentation. |
|__0x0010__ |__0x0040__ | |__REG_CM_SEL__ | |__Transceiver Access Register__ |
| | |[7:0] |CM_SEL[7:0] |RW | Transceiver common-DRP sel, set to 0xff for broadcast. |
|__0x0011__ |__0x0044__ | | __REG_CM_CONTROL__ | |__Transceiver Access Register__ |
| | |[28] |CM_WR |RW | Transceiver common-DRP sel, set to 0x1 for write, 0x0 for read. |
| | |[27:16] |CM_ADDR[11:0] |RW | Transceiver common-DRP read/write address. |
| | |[15:0] |CM_WDATA[15:0] |RW | Transceiver common-DRP write data. |
|__0x0012__ |__0x0048__ | | __REG_CM_STATUS__ | |__Transceiver Access Register__ |
| | |[16] |CM_BUSY |RO | Transceiver common-DRP access busy (0x1) or idle (0x0). |
| | |[15:0] |CM_RDATA[15:0] |RW | Transceiver common-DRP read data. |
|__0x0018__ |__0x0060__ | | __REG_CH_SEL__ | |__Transceiver Access Register__ |
| | |[7:0] |CH_SEL[7:0] |RW | Transceiver channel-DRP sel, set to 0xff for broadcast. |
|__0x0019__ |__0x0064__ | |__REG_CH_CONTROL__ | |__Transceiver Access Register__ |
| | |[28] |CH_WR |RW | Transceiver channel-DRP sel, set to 0x1 for write, 0x0 for read. |
| | |[27:16] |CH_ADDR[11:0] |RW | Transceiver channel-DRP read/write address. |
| | |[15:0] |CH_WDATA[15:0] |RW | Transceiver channel-DRP write data. |
|__0x001a__ |__0x0068__ | |__REG_CH_STATUS__ | |__Transceiver Access Register__ |
| | |[16] |CH_BUSY |RO | Transceiver channel-DRP access busy (0x1) or idle (0x0). |
| | |[15:0] |CH_RDATA[15:0] |RW | Transceiver channel-DRP read data. |
|__0x0020__ |__0x0080__ | |__REG_ES_SEL__ | |__Transceiver Access Register__ |
| | |[7:0] |ES_SEL[7:0] |RW | Transceiver eye-scan-DRP sel, set to 0xff for broadcast. |
|__0x0028__ |__0x00a0__ | |__REG_ES_REQ__ | |__Transceiver eye-scan Request Register__ |
| | |[0] |ES_REQ |RW | Transceiver eye-scan request, set this bit to initiate an eye-scan, this bit auto-clears when scan is complete. |
|__0x0029__ |__0x00a4__ | |__REG_ES_CONTROL_1__ | |__Transceiver eye-scan Control Register__ |
| | |[4:0] |ES_PRESCALE[4:0] |RW | Transceiver eye-scan control, refer Xilinx documentation. |
|__0x002a__ |__0x00a8__ | |__REG_ES_CONTROL_2__ | |__Transceiver eye-scan Control Register__ |
| | |[25:24] |ES_VOFFSET_RANGE[1:0] |RW | Transceiver eye-scan control, refer Xilinx documentation. |
| | |[23:16] |ES_VOFFSET_STEP[7:0] |RW | Transceiver eye-scan control, refer Xilinx documentation. |
| | |[15:8] |ES_VOFFSET_MAX[7:0] |RW | Transceiver eye-scan control, refer Xilinx documentation. |
| | |[7:0] |ES_VOFFSET_MIN[7:0] |RW | Transceiver eye-scan control, refer Xilinx documentation. |
|__0x002b__ |__0x00ac__ | |__REG_ES_CONTROL_3__ | |__Transceiver eye-scan Control Register__ |
| | |[27:16] |ES_HOFFSET_MAX[11:0] |RW | Transceiver eye-scan control, refer Xilinx documentation. |
| | |[11:0] |ES_HOFFSET_MIN[11:0] |RW | Transceiver eye-scan control, refer Xilinx documentation. |
|__0x002c__ |__0x00b0__ | |__REG_ES_CONTROL_4__ | |__Transceiver eye-scan Control Register__ |
| | |[11:0] |ES_HOFFSET_STEP[11:0] |RW | Transceiver eye-scan control, refer Xilinx documentation. |
|__0x002d__ |__0x00b4__ | |__REG_ES_CONTROL_5__ | |__Transceiver eye-scan Control Register__ |
| | |[31:0] |ES_STARTADDR[31:0] |RW | Transceiver eye-scan control, DMA start address (ES data is written to this memory address). |
|__0x002e__ |__0x00b8__ | |__REG_ES_STATUS__ | |__Transceiver eye-scan Status Register__ |
| | |[0] |ES_STATUS[0] |RO | If set, indicates an error in ES DMA. |
|__0x0030__ |__0x00c0__ | |__REG_TX_DIFFCTRL__ | |__Transceiver primitive control, refer Xilinx documentation.__ |
| | |[31:0] |REG_TX_DIFFCTRL[31:0] |RW | TX driver swing control. |
|__0x0031__ |__0x00c4__ | |__REG_TX_POSTCURSOR__ | |__Transceiver primitive control, refer Xilinx documentation.__ |
| | |[31:0] |REG_TX_POSTCURSOR[31:0] |RW | Transmiter post-cursor TX pre-emphasis control. |
|__0x0032__ |__0x00c8__ | |__REG_TX_PRECURSOR__ | |__Transceiver primitive control, refer Xilinx documentation.__ |
| | |[31:0] |REG_TX_PRECURSOR[31:0] |RW | Transmiter pre-cursor TX pre-emphasis control. |

### Software Guidelines

The system must have active DRP and reference clocks before any software access. The software is expected to write necessary control parameters to LPM_DFE_N, RATE, SYSCLK_SEL, OUTCLK_SEL register bits and then set RESETN bit to 0x1. After which monitor the STATUS bit to be set. There are no other requirements for initialization.

The DRP access is identical for common and channel interfaces. The SEL bits may be set to a specific transceiver lane or 0xff to broadcast. A write to the CONTROL register (bits WR, ADDR, WDATA) initiates DRP access in hardware. A read to this register has no effect. In order to write to the transceiver, set WR to 0x1 with the address. In order to read from the transceiver, set WR to 0x0 with the address. As soon as this register is written, the BUSY signal is set and is cleared only after the access is complete. The broadcast read is a logical OR of all the channels. After an access is started, do NOT interrupt the core for any reason (including setting RESETN to 0x0), allow the access to finish itself. Though the core itself is immune to a software abort, the transceiver may fail on further accesses and may require a system-wide reset.

The eye-scan feature also allows a SEL option and a broadcast has the effect of a combined mask. That is, the error counter will be zero ONLY if all the transceiver error counters are zero. To start eye-scan, set ES_REQ to 0x1 and wait for the same bit to self-clear. If eye-scan needs to be stopped, set the ES_REQ bit to 0x0.

__[Return to JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework)__

__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

<br>  

|||
| --- | --- |
|Information from this site was obtained from |<a href="https://wiki.analog.com/resources/fpga/docs/axi_adxcvr"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/>|

# AXI_ADXCVR

The AXI_ADXCVR is a transceiver core used to implement a JESD204B device link. This core itself does NOT instantiate any transceiver primitives, but is expected to be interfaced with the Transceiver cores. A single AXI_ADXCVR core must interface with a JESD204B device. The pair may have multiple links per interface, but all the interface parameters must be identical. The core allows transceiver sharing across asymmetrical and multiple links across the receive and transmit pairs.

## Features

  * A simple SW interface, software is only expected to bring the core out of reset and monitor the status. The transceiver initialization sequence walk through is fully handled by the HDL.
  * Transceiver sharing is supported with the Avalon Interface active.
  * Supports up to 16 transceiver lanes per link.

### Parameters

| Name | Description | Default Value|
| --- | --- |:---:|
| ___ID___ | Instance identification number, if more than one instance is used. | 0 |
| ___NUM_OF_LANES___ | The number of lanes (primitives) used in this link. | 4 |
| ___TX_OR_RX_N___ | If set (0x1), configures the link in transmit mode, otherwise receive. | 0 |

### Interface


| Interface | Pin | Type | Description |
| --- | --- | --- | --- |
| ___axi clk___ | ___s_axi_aclk___ | Input | The CPU clock. | 
| ___axi resetn___ | ___s_axi_aresetn___ | Input | The CPU reset (internally used asynchronous to the axi_clk). | 
| ___Slave-AXI___ | ___s_axi\_\*___ | IO | The link management interface, must be connected to a CPU master. | 
| ___PHY___ | ___up_ready___ | Input | If set, indicates that the link is up and active. 1 for each lane. | 
| ___PHY___ | ___up_pll_locked___ | Input | If set, indicates that the XCVR PLL is locked. | 
| ___PHY___ | ___up_rst___ | Output | If set, indicates that the PHY is still in Reset. | 

### Register Map

|Address | |Bits |Name |Type |Description |
| --- | --- | --- | --- | --- | --- |
|DWORD |BYTE | | | | |
|__0x0000__ |__0x0000__ | |__VERSION__ | |__Version Register__ |
| | |[31:0] |VERSION[31:0] |RO |Version number. |
|__0x0001__ |__0x0004__ | |__ID__ | |__Instance Identification Register__ |
| | |[31:0] |ID[31:0] |RO |Instance identifier number. |
|__0x0002__ |__0x0008__ | | __SCRATCH__ | |__Scratch (GP R/W) Register__ |
| | |[31:0] |SCRATCH |RW |Scratch register. |
|__0x0004__ |__0x0010__ | | __UP_RESETN__ | |__Reset Control Register__ |
| | |[0] |UP_RESETN |RW | If clear, link is held in reset, set this bit to 0x1 to activate link. Note that the reference clock and DRP clock must be active before setting this bit. |
|__0x0005__ |__0x0014__ | | __UP_READY__ |  | __XCVR Ready__ |
| | |[0] |UP_READY |RO | Set to 1 when ALL 4 XCVRs are Ready |
|__0x0006__ |__0x0018__ | | __UP_STATUS__ | |__XCVR Status__ |
| | |[4] |UP_STATUS | RO | XCVR PLL Locked. |
| | |[3:0] |UP_STATUS | RO | XCVR Ready, 1 per link. |
|__0x0009__ |__0x0024__ | | __UP_RPARAM__ | |__Module Parameters__ |
| | |[31:16] |UP_RPARAM |RO |Not Used. Always '0' |
| | |[15:9] |UP_RPARAM |RO |TX_RX_N parameter status. '1'=TX, '0'=RX |
| | |[8] |UP_RPARAM |RO |Not Used. Always '0' |
| | |[7:0] |UP_RPARAM |RO |NUM_OF_LANES parameter status |


### Software Guidelines

The system must have active DRP and reference clocks before any software access. The software is expected to write necessary control parameters to LPM_DFE_N, RATE, SYSCLK_SEL, OUTCLK_SEL register bits and then set RESETN bit to 0x1. After which monitor the STATUS bit to be set. There are no other requirements for initialization.



__[Return to JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework)__

__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

<br>  

|||
| --- | --- |
|Information from this site was obtained from |<a href="https://wiki.analog.com/resources/fpga/docs/axi_adxcvr"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/>|

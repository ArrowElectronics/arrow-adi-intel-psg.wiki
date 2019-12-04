# ADI JESD204B Receive Peripheral Linux Driver


## Supported Devices

  * [ADI JESD204B Receive Peripheral](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_jesd204_rx)

## Description

The AXI JESD204B RX peripheral driver is a simple driver that supports the [ADI JESD204B Receive Peripheral](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/axi_esd204_rx). The driver reads JESD204B link configuration data from the devicetree and configures the peripheral accordingly. After configuration has completed the JESD204B link is enabled. Link state can be monitored through sysfs files.

## Source Code

___ Where do we drop code files ? ___


### Status

| Source | Mainlined? |
| --- | --- |
| [drivers/iio/jesd204/axi_jesd204_rx.c](http://github.com/analogdevicesinc/linux/blob/master/drivers/iio/jesd204/axi_jesd204_rx.c) | No |

## Files
| Function | File |
| --- | --- |
| driver  | [drivers/iio/jesd204/axi_jesd204_rx.c](http://github.com/analogdevicesinc/linux/blob/master/drivers/iio/jesd204/axi_jesd204_rx.c) |


## Example platform device initialization

The AXI JESD204B driver is a platform driver and can currently only be instantiated via device tree.

Required devicetree properties:
  * **compatible**: Must always be "adi,axi-jesd204-rx-1.00.a"
  * **reg**: Base address and register area size. This parameter expects a register range.
  * **interrupts**: Property with a value describing the interrupt number.
  * **clock-names**: List of input clock names - "s_axi_aclk", "device_clk"
  * **clocks**: Clock phandles and specifiers (See clock bindings for details on clock-names and clocks).
  * **adi,frames-per-multiframe**: Number of frames per multi-frame (__K__)
  * **adi,octets-per-frame**: Number of octets per frame (__N__)

Optional devicetree properties:
  * **adi,high-density**: If specified the JESD204B link is configured for high density (__HD__) operation.

Example:

```
		jesd204b-rx@77b00000 {
			compatible = "adi,axi-jesd204-rx-1.00.a";
			reg = <0x77b00000 0x10000>;
			interrupts = <0 56 4>;

			clock-names = "s_axi_aclk", "device_clk";
			clocks = <&clkc 14>, <&ad9528 13>;

			adi,octets-per-frame = <32>;
			adi,frames-per-multiframe = <4>;
		};
```

## Enabling Linux driver support

Configure kernel with "make menuconfig" (alternatively use "make xconfig" or
"make qconfig")

```
Linux Kernel Configuration
	Device Drivers  --->
	<*>     Industrial I/O support --->
	    --- Industrial I/O support
	    -*-   Enable ring buffer support within IIO
	    -*-     Industrial I/O lock free software ring
	    -*-   Enable triggered sampling support

            <*>   JESD204 High-Speed Serial Interface Support  --->
	        [--snip--]
		<*>   Analog Devices AXI JESD204B RX Support
	        [--snip--]
```



__[Return to JESD204B Interface Framework](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd204b-interface-framework)__

<br>  

|||
| --- | --- |
|Information from this site was obtained from |<a href="https://wiki.analog.com/resources/tools-software/linux-drivers/jesd204/axi_jesd204_rx"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/>|

### AXI_ADXCVR

The AXI_ADXCVR is a transceiver core used to implement a JESD204B device link. The core itself does NOT instantiate any transceiver primitives, but is expected to be interfaced with the [UTIL_ADXCVR](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/util_adxcvr) core. A single AXI_ADXCVR core must interface with a JESD204B device. The pair may have multiple links per interface, but all the interface parameters must be identical. The core allows transceiver sharing across asymmetrical and multiple links across the receive and transmit pairs.

#### Features

  * A simple SW interface, software is only expected to bring the core out of reset and monitor the status. The transceiver initialization sequence walk through is fully handled by the HDL.
  * Transceiver sharing is supported with the Avalon Interface active.
  * Statistical 2D EyeQ fully implemented in HDL.
  * Supports up to 16 transceiver lanes per link.


__[Return to JESD204B Stack IP](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/jesd201b-ip-stack)__

__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__

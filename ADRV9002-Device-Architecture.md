## Under Construction

### Theory of Operation
The ADRV9002 is a highly integrated, radio frequency (RF) agile transceiver offering dual transmitters and receivers, integrated synthesizers, and digital signal processing functions. The IC delivers a versatile combination of the high performance and low power consumption demanded by 3G and 4G macro cell TDD base station applications. 

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9009_full_bd.png" width="700" />
<br></br>

#### Transmitter (Tx)

The ADRV9002 transmitter section consists of two identical and independently controlled channels that provide all digital
processing, mixed-signal, and RF blocks necessary to implement a direct conversion system while sharing a common frequency
synthesizer. The digital data from the JESD204B lanes passes through a fully programmable, 128-tap FIR filter with variable interpolation rates. The FIR output is sent to a series of interpolation filters that provide additional filtering and interpolation prior to reaching the DAC. Each 14-bit DAC has an adjustable sample rate.
When converted to baseband analog signals, the in phase (I) and quadrature (Q) signals are filtered to remove sampling artifacts and are fed to the upconversion mixers. Each transmitter chain provides a wide attenuation adjustment range with fine granularity to optimize SNR.


#### Receiver (Rx)

The ADRV9002 receiver contains all the blocks necessary to receive RF signals and convert them to digital data usable by a baseband processor (BBP). Each receiver can be configured as a direct conversion system that supports up to a 200 MHz bandwidth. Each receiver contains a programmable attenuator stage, followed by matched I and Q mixers that downconvert received signals to baseband for digitization.
Gain control can be achieved by using the on-chip AGC or by allowing the BBP make gain adjustments in a manual gain control mode. Performance is optimized by mapping each gain control setting to specific attenuation levels at each adjustable gain block in the receiver signal path. Additionally, each channel contains independent receive signal strength indicator (RSSI) measurement capability, dc offset tracking, and all circuitry necessary for self calibration.
The receivers include ADCs and adjustable sample rates that produce data streams from the received signals. The signals can be conditioned further by a series of decimation filters and a programmable FIR filter with additional decimation settings. The sample rate of each digital filter block is adjustable by changing decimation factors to produce the desired output data rate.

<br>

[**Return to ADRV9002 Platform Board Architecture**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Board-Architecture#analog-devices-adrv9009-wideband-pcbz-development-board)



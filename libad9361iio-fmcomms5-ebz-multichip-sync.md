# Synchronizing Multiple AD9361 Devices  

## Overview  

Some systems may require more complex configurations that combine multiple devices. Operating multiple [_AD9361&trade;_](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/AD9361) devices while trying to coordinate data for each channel of each device is not practical for devices that operate independently without any mechanism for aligning data timing. Data synchronization into and out of multiple devices is required to implement such configurations.

The _AD9361&trade;_ contains the external control inputs and internal circuitry needed to synchronize _baseband_ sampling and data clocks, allowing the system design to utilize multiple devices in parallel with equivalent performance to a single device. 

Unfortunately, the _AD9361&trade;_ does not include internal RF synchronization. The ability to synchronize the internal RF local oscillators is not available without some external assistance. Luckily this is trivial to do in today's FPGA systems, and will be explored below. An alternative option of using an external _LO_ will also be explored.

## Multi-Chip Sync (MCS)  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/AD9361_block_diag.PNG" width="700" />  

The figure shows a simplified block diagram of the _AD9361&trade;_. The device utilizes a _fractional-N synthesizer_ in the baseband PLL block to generate the desired sample rate for a given system. This synthesizer generates the ADC sample clock, DAC sample clock, and baseband digital clocks from any reference clock in the frequency range specified for the reference-clock input.

For _MIMO_ systems requiring more than two input or two output channels, multiple _AD9361&trade;_ devices and a common reference oscillator are required. The _AD9361&trade;_ provides the capability to accept an external reference clock and synchronize operation with other devices using simple control logic. This detail is left off the simplified block diagram above.

Each AD9361&trade; includes its own _baseband PLL_ that generates sampling and data clocks from the reference clock input, so an additional control mechanism is required to synchronize multiple devices. A logical _SYNC_IN_ pulse input is needed to align each device’s _data_ clock with a common reference. Having a quick peek in the schematics of the [schematics](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/hardware#downloads) shows how this is done. The [_ADCLK846&trade;_](http://www.analog.com/ADCLK846) (U301) _Clock-Fanout Buffer_, accepts a 40MHz _Rakon_ oscillator (Y301), and drives:
  * __XTALN_A__ to the _A_ _AD9361&trade;_ device, ((_XTALN_ pin is floating, as the datasheet says to do))
  * __XTALN_B__ to the _B_ _AD9361&trade;_ device. 
  * __REF_CLK_FMC__ back to the _FMC_ connector.
The ___SYNC_IN___ pin on the _AD9361&trade;_ is driven directly from the FPGA, length matched to both _AD9361&trade;_ devices, so the edge hits both parts at the same time.

The total number of devices that can be connected in parallel is limited only by the drive capability of the clock and logic signals. Although on the _FMCOMMS5_, we show 2 devices, this can be extended to _n_ devices.

From a hardware perspective - this is all that is necessary. From a software perspective, this is when things get interesting. It's a matter of programming a few registers properly (in the right order), and then asserting the ___SYNC_IN___ at the right time.

### Linux  

There is a small _AD9361&trade;_ helper library that helps manages the _mcs_ issues, that is common between all [_IIO_]( https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio) software (the [iio-oscilloscope](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope), and the various network backends)

[libad9361](https://github.com/analogdevicesinc/libad9361-iio) helper library for _IIO_ applications. _(Note:  you will leave this site by clicking here)_

Specifically, in [ad9361_multichip_sync.c](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/ad9361_multichip_sync.c)  Line 108  

Calling the function with the two devices is all that is necessary. You can see it being used in the osc application [here](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/fmcomms2_adv.c)  Line 743.

To install the library on your system, follow the instructions below:  
  
    $ git clone https://github.com/analogdevicesinc/libad9361-iio.git  
    $ cd libad9361-iio  
    $ cmake ./  
    $ make  
    $ sudo make install  
  

### No-OS  

Before initializing the parts using the ___ad9361_init (struct ad9361_rf_phy *ad9361_phy, AD9361_InitParam *init_param)___ function, AD9361_InitParam.gpio_sync should be set accordingly to your setup (for example: [default_init_param.gpio_sync = GPIO_SYNC_PIN](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/main.c) Line 381).

After the parts were initialized, calling the function ___ad9361_do_mcs(struct ad9361_rf_phy *phy_master, struct ad9361_rf_phy *phy_slave)___ function is all that is necessary (for example: [_ad9361_do_mcs(ad9361_phy, ad9361_phy_b)_](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/main.c)  Line 445).

### When it's needed to go through an _MCS_ sequence  

Any time that software can effect things that can make the part go out of sequence, it's necessary to repeat these steps. This would be any time changes are made to:
  * Baseband PLL (_BBPLL_) rate (device data rates)
  * FIR Filter Enable/Disable in case the _BBPLL_ must change
  * Changing either _Tx_ or _Rx_ _LO_ settings

## RF Phase difference  

As mentioned above, the _AD9361&trade;_ does not include internal RF synchronization internally, and needs a little help. 

There are two methods to solve this issue:
  - measure the phase difference in the internal LOs, and correct in the FPGA
  - use an external LO signal  


### Internal LOs + FPGA  

In this section, we assume that you have read and understood the math parts of [_IQ Rotation and Correction_](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/IQ-Rotation-and-Correction) section, and we will focus here on the practical aspects of things.

The FMCOMMS5 board includes two [_ADG918&trade;_](http://www.analog.com/ADG918) wide band (-3dB @ 4GHz) switches that are used to connect either _Tx1B_ from either _AD9361&trade;_ device to _Rx1C_ on either _AD9361&trade;_ device. This allows four different states:
<table>
<th>Output \ Input<th>Device A (Rx1C)</th><th>Device B (Rx1C)</th>
<tr><td>Device A (Tx1B)</td><td> <b>1</b></td><td><b>2</b></td></tr>
<tr><td>Device B (Tx1B)</td><td><b>3</b></td><td><b>4</b></td></tr></table>  

controlled by _2_ different GPIO pins from the FPGA (___CAL_SW_1___ and ___CAL_SW_2___).  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/switches.png" width="600" />  


We can use this to find the phase difference the in two difference receivers (A and B)(Theta-RX) .  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/thetaRX_img1.png" />  
 
Since our minimal switch matrix doesn't include a _splitter_ (which would have a phase error of it's own), we need to have a multiple step measurement, and use a common reference of either of the transmitters (in this case <m>Tx1B_{A}</m>. To keep the math correct, we add zero to the above equation.  In this case:  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/tx1b_img1.png" />    

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/thetaRX_img2.png" />   

Simple algebraic rearranging, provides a simple difference of phase measurement.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/thetaRX_img3.png" />  

The transmitter is the same - by using a common receiver, comparing two transmit paths is quite easy.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/thetaTX_img1.png" />  
<br><br>  

To measure _Theta_(Tx)_ and _Theta_(Rx_) at the same time, we use a function of the HDL, which loops back a transmitter channel into a receiver channel. This gives us a time reference between _Rx_ and _Tx_ that never changes. It is well understood that the digital signal in _Tx_ is not the same phase as the analog Tx signal, but we are only using things as a reference. The absolute position doesn't really matter. It's just a function of stepping through the four setups, and driving the difference to the same. The math to (a) calculate the difference in phases, or  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/theta_minux_theta.png" />  
and how to correct for this phase difference inside the FPGA is detailed [here](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/IQ-Rotation-and-Correction).  

In reality, we should just be able to measure the difference, and set the other difference to the same, but we find it visually appealing to drive all the differences to zero. This is done at the application level - for the osc application, it's in [_AD9361&trade;_ advanced plugin](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/fmcomms2_adv.c).

<!--
Probably need to replace this with Arrow contact info
If you have questions about the code - please [ask](http://ez.analog.com/community/linux-device-drivers/linux-software-drivers).
-->

### When it's needed to go through a internal LO phase calibration sequence  

Any time that software can effect things that can make the _RF LOs_ to go out of phase, it's necessary to repeat these steps. This would be any time changes are made to:
  * To the internal _RX/TX RFPLLs_ (_LOs_) 
  * The _MCS_ is done

This change does include internal changes, like if you place the _AD9361&trade;_ into _TDD mode_ (where the _LOs_ or _LO dividers_ get powered off). What this really means - is you can't use the _AD9361&trade;_ in _TDD mode_ (where the _LOs_ get turned off) and get phase coherency at the RF level. Users are suggested to keep the _LOs_ on, by using _FDD mode_.  

### External LO generation  

<br><br>

__[Return to IIO Oscilloscope](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope)__  

  
<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
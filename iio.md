# Linux Industrial I/O Subsystem:  IIO  


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iio.png" width="500" />  

## IIO Overview  

- The _Industrial I/O subsystem_ is intended to provide support for devices that in some sense are _analog-to-digital_ or _digital-to-analog_ converters (ADCs, DACs).  
- Devices that fall into this category are:
    * ADCs
    * Accelerometers
    * Gyros
    * IMUs
    * Capacitance to Digital Converters (CDCs)
    * Pressure Sensors
    * Color, Light and Proximity Sensors
    * Temperature Sensors
    * Magnetometers
    * DACs
    * DDS (Direct Digital Synthesis)
    * PLLs (Phase Locked Loops)
    * Variable/Programmable Gain Amplifiers (VGA, PGA) 

- The overall aim is to fill the gap between the somewhat similar _hwmon_ and _input_ subsystems.  
- _Hwmon_ is very much directed at low sample rate sensors used in applications such as fan-speed control and temperature measurement.  
- _Input_, as it's name suggests, is focused on human-interaction input devices:
    * Keyboard
    * Mouse
    * Touch Screen
    * Joystick

- In some cases there is considerable overlap between these and _IIO_.

- A typical device falling into the IIO-category would be connected via _SPI_ or _I2C_.
- However typical _DMA_ operated devices such as ones connected to a high-speed synchronous serial (_McBSP_, _SPORT_) or high-speed synchronous parallel (_EPI_, _PPI_) or _FPGA_ peripherals are also subject to this subsystem.  
- Since latter ones unlike SPI or I2C are not generally abstracted by Linux bus drivers they are subject to processor platform dependent implementations.
  
<br>  

## IIO Subsystem Overview  
  
<br>  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iio_block_view.png" width="550" vspace="20" hspace="20"/>  
  

### Functionality of IIO  

- Basic device registration and handling
- Polled access to device channels via _sysfs_
- Event _chrdevs_  
    * These are similar to _input_ in that they provide a route to _user space_ for hardware-triggered events. Such events include threshold detectors, free-fall detectors and more complex action detection.  The events themselves are currently very simple with merely an event code and a timestamp.  Any data associated with the event must be accessed via polling.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/help_message1.PNG" width="900" />  
  

- Hardware-ring buffer support
- Some recent sensors have included FIFO / ring buffers on the sensor chip.  
    * These greatly reduce the load on the host CPU by buffering relatively large numbers of data samples based on an internal sampling clock.
- Each ring buffer typically has an _event chrdev_ (similar to the more general ones above) to pass on events such as _buffer 50% full_ and an _access chrdev via_, which the raw data itself may be read back.
- Trigger and software ring buffer (_kfifo_) support  


### Trigger and software ring buffer support  

In many data analysis applications it is useful to be able to capture data based on some external signal (trigger).  
These triggers might be any of the following: 
- a data ready signal  
- a gpio line connected to some external system  
- an on-processor periodic interrupt  
-  _user space_ reading a specific file in _sysfs_  
  

A single trigger many initialize data capture or reading from a number of sensors.  
These triggers are used in _iio_ to fill software _ring buffers_ acting in a very similar fashion to the hardware buffers described above.  Triggers can be completely unrelated to the sensor itself

#### Standalone trigger drivers  

<table border=0>
<th>name</th><th>description</th>
<tr><td valign="center">iio-trig-gpio</td><td valign="center">Provide support for <i>GPIO</i> pins as <i>IIO</i> triggers</td></tr>
<tr><td valign="center">iio-trig-rtc</td><td valign="center">Provide support for using periodic capable real-time clocks as <i>IIO</i> triggers</td></tr>
<tr><td valign="center"><a href=https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-trig-sysfs>iio-trig-sysfs</a></td><td valign="center">Provide support for using <i>SYSFS</i> as <i>IIO</i> triggers</td></tr>
<tr><td valign="center"><a href=https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-trig-bfn-timer>iio-trig-bfin-timer</a></td><td valign="center">Provide support for <i>Blackfin</i> timer as <i>IIO</i> triggers</td></tr>
</table>  
<br>  


### Industrial I/O Subsystem In-Kernel Interfaces  
  
The _IIO subsystem_ can act as a layer under other elements of the kernel providing a means of obtaining ADC-type readings or of driving DAC-type signals.  The functionality supported will grow as use cases arise.  
  

### IIO Ring Buffer / kfifo  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ringbuffer.png" width="600" hspace="20" vspace="30" />  
  
<br>  


- IIO uses a ring buffer also called circular buffer which is a data structure that uses a single, fixed-size buffer as if it were connected end-to-end.
- This structure is well suited for buffering data streams. These buffers are typically used to solve the producer-consumer problem. In some applications it is desired for the producer (e.g., an ADC) to overwrite old data if the consumer (e.g., the User Space Application) is unable to momentarily keep up. But typically the buffer is sized to provide adequate space so that this circumstance should never happen.



## Pointers  

- [IIO mailing list](mailto:linux%20%5Bdash%5D%20iio%20%5Bat%5D%20vger%20%5Bdot%5D%20kernel%20%5Bdot%5D%20org)  
- [IIO Linux Kernel Documentation sysfs-bus-iio-*](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/ABI/testing)  
  
- [IIO Documentation](https://git.kernel.org/pub/scm/linux/kernel/git/gregkh/staging.git/tree/drivers/staging/iio/Documentation?id=refs/heads/staging-next)
- [IIO test and visualization application](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope)  
- [libiio - IIO system library](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio)  
- [Pointers and good books](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/references-and-pointers)  
- [IIO High Speed](http://events.linuxfoundation.org/sites/events/files/slides/iio_high_speed.pdf)
- [Video from FOSDEM of how IIO is used in SDR applications](http://ftp.heanet.ie/mirrors/fosdem-video/2015/devroom-software_defined_radio/iiosdr.mp4)  
- [libiio API introduction presentation video](https://www.youtube.com/watch?v=CS9NuRBzN5Y)  
  
  
<b><u>Need Help?</u></b>  
- [Analog Devices Linux Device Drivers Help Forum]( http://ez.analog.com/community/linux-device-drivers/linux-software-drivers) 
- [Ask a question](http://ez.analog.com/discussion/create!input.jspa?containerType=14&containerID=2076)  


<br>  

#### [Next- Libiio](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio)
#### [Return to Table of Contents](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#Table-of-Contents)
__[Return to Arrow Highspeed Converter Platforms Home](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#arrow-high-speed-converter-platforms-featuring-technology-from-analog-devices--intel-psg)__  
    
<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>



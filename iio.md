___In Progress___  

## Linux Industrial I/O Subsystem:  IIO  


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iio.png" width="600" />  

### IIO Overview  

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

### IIO Subsystem Overview  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iio_block_view.png" width="600" />  
  

#### Functionality of IIO  

- Basic device registration and handling
- Polled access to device channels via _sysfs_
- Event _chrdevs_  
    * These are similar to _input_ in that they provide a route to _user space_ for hardware-triggered events. Such events include threshold detectors, free-fall detectors and more complex action detection.  The events themselves are currently very simple with merely an event code and a timestamp.  Any data associated with the event must be accessed via polling.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/blob/master/images/help_message1.png" width="800" />  



  * Hardware ring buffer support
  * Some recent sensors have included fifo / ring buffers on the sensor chip.
  * These greatly reduce the load on the host CPU by buffering relatively large numbers of data samples based on an internal sampling clock.
  * Each ring buffer typically has an event chrdev (similar to the more general ones above) to pass on events such as buffer 50% full and an access chrdev via which the raw data it self may be read back.
  * Trigger and software ring buffer (kfifo) support

==== Trigger and software ring buffer support ====

  * In many data analysis applications it is useful to be able to capture data based on some external signal (trigger).
  * These triggers might be a
    * data ready signal
    * gpio line connected to some external system
    * on processor periodic interrupt.
    * User space reading a specific file in sysfs.
  * A single trigger many initialize data capture or reading from a number of sensors.
  * These triggers are used in iio to fill software ring buffers acting in a very similar fashion to the hardware buffers described above.
  * Triggers can be completely unrelated to the sensor itself

=== Standalone trigger drivers ===

{{page>software:linux:docs:iio:iio_snippets#Standalone trigger drivers&noheader&firstseconly&noeditbtn}}

==== Industrial I/O Subsystem In-Kernel Interfaces ====

The IIO subsystem can act as a layer under other elements of the kernel
providing a means of obtaining ADC type readings or of driving DAC type
signals.  The functionality supported will grow as use cases arise.
==== IIO Ring Buffer / kfifo ====

{{:software:linux:docs:ringbuffer.png}}

  * IIO uses a ring buffer also called circular buffer which is a data structure that uses a single, fixed-size buffer as if it were connected end-to-end.
  * This structure is well suited for buffering data streams. These buffers are typically used to solve the producer-consumer problem. In some applications it is desired for the producer (e.g., an ADC) to overwrite old data if the consumer (e.g., the User Space Application) is unable to momentarily keep up. But typically the buffer is sized to provide adequate space so that this circumstance should never happen.



====== Pointers ======

{{page>software:linux:docs:iio:iio_snippets#iio pointers&noheader&firstseconly&noeditbtn}}  

<br>  
  
__[Return to Arrow Highspeed Converter Platforms Home](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#arrow-high-speed-converter-platforms-featuring-technology-from-analog-devices--intel-psg)__

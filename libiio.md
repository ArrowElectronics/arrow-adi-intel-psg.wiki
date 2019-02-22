### What is libiio? ###  


___in progress !___  


Libiio is a library that has been developed by Analog Devices to ease the development of software interfacing Linux [[/software/linux/docs/iio/iio|Industrial I/O (IIO)]] devices.

The library abstracts the low-level details of the hardware, and provides a simple yet complete programming interface that can be used for advanced projects.

The library is composed by one high-level API, and several backends:
  * the "local" backend, which interfaces the Linux kernel through the sysfs virtual filesystem,
  * the "network" backend, which interfaces the ''iiod'' server through a network link.

The IIO Daemon (IIOD) server is a good example of an application that uses //libiio//. It creates a libiio context that uses the "local" backend, and then share it on the network to any client application using the "network" backend of libiio and connected to the server.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/libiio_diagram.png" width="400" />

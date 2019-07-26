# Install Required Software
There are a few software components which need to be installed in order to run this demo successfully:

1. [DHCP Server](#dhcp-server)
2. [IIO Oscilloscope&trade;](#iio-oscilloscope)
3. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/)  


## DHCP Server

The Host computer is connected via ethernet directly to the target board. A DHCP server facility is provided to set up IP addresses for both the host and the target. The host is hard wired to 192.168.0.1 and the target is allocated 192.168.0.2
When using the IIO Oscilloscope&trade; application or any other User Space application designate the target address as 192.168.0.2

* Acquire [dhcp_server.7z](https://s3.amazonaws.com/arrow_sjk/dhcp_server.7z).
* Unzip the file.


## IIO Oscilloscope&trade;

IIO Oscilloscope&trade; is a tool developed by Analog Devices. It can be downloaded for Windows or Linux from this web site: 
https://github.com/analogdevicesinc/iio-oscilloscope/releases (Download and install v0.10)


__[Next- Run the Demonstration](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Run-the-Demonstration-(ADRV9375))__ <br>
__[Prev- Install Required Hardware](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Hardware-(ADRV9375))__ <br>  

[**Return to Quick Start Guide Table of Contents**](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Quick-Start-Guide)
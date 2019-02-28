# What is libiio?    


_libiio_ is a library that has been developed by ___Analog Devices___ to ease the development of software interfacing Linux [Industrial I/O (IIO)](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio) devices.

The library abstracts the low-level details of the hardware, and provides a simple yet complete programming interface that can be used for advanced projects.

The library is composed by one high-level API, and several backends:
  * the _local_ backend, which interfaces the Linux kernel through the _sysfs_ virtual filesystem,
  * the _network_ backend, which interfaces the _iiod_ server through a network link.

The _IIO Daemon_ (IIOD) server is a good example of an application that uses _libiio_. It creates a libiio context that uses the _local_ backend, and then shares it on the network to any client application using the _network_ backend of libiio and connected to the server.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/libiio_diagram.png" width="400" hspace="20" vspace="20" />
  
  
## Network Backends  

If you just want to use _libiio_ and _iiod_, which may be on a pre-compiled image - there are many places to which you can stream data
  * [MATLAB and Simulink](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/matlab-simulink)
  * [Visual Analog](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/visual-analog)
  * [IIO oscilloscope for Windows](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope)  
  * <!--[-->GNU Radio<!--](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/gnu-radio)-->  

## Where to get libiio?  


### Download Libiio  
  
The _libiio_ library can be obtained on the [Github](http://github.com/analogdevicesinc/libiio) page of the project.  

### Libiio installer for Windows  
- [Installer for latest stable build (Windows 32-bit/64-bit)](https://github.com/analogdevicesinc/libiio/releases)  
- [Intaller for latest nightly build (Windows 32-bit/64-bit) (may be unstable/buggy)](https://ci.appveyor.com/project/analogdevicesinc/libiio/build/artifacts?branch=master)  


## How to build it?  

### Building on the Linux Host Target  

Building libiio is pretty straightforward.

The first step is to fetch the dependencies, which as of now is only ___libxml2___.
On a Debian-flavoured GNU/Linux distribution, like _Ubuntu_ for instance  

    $ sudo apt-get install libxml2 libxml2-dev bison flex libcdk5-dev cmake  

Depending on the backend (how you want to attach the IIO device), you may need at least one of:  

    $ sudo apt-get install libaio-dev libusb-1.0-0-dev libserialport-dev libxml2-dev libavahi-client-dev doxygen graphviz  


Then, you can clone the GIT repository:  

    $ git clone https:%%//%%github.com/analogdevicesinc/libiio.git  

Finally, in the ___libiio/___ directory:  

    $ cmake ./  
    $ make all    
    $ sudo make install  


This will build and install _libiio_ to __/usr__. Note that it is possible to install to a different location by setting the __PREFIX__ variable.

To build _iio oscilloscope_ you'll have to make sure _libiio_ directories can be found.  One way to do this given that its installed to _/usr/lib_ is add it to your sessions ___PATH___:  
  
    $ PATH=/usr/lib/:$PATH  
  

#### Understanding which libiio is being used  
  
During development, sometimes it can be a puzzle which version of _libiio_ is being used. An easy way to tell is to do something like the following in the _~/github/libiio directory_:  
  

    $ **git describe --tags    
    v0.8-13-g6847e22  


To check what is running (from _~/githib/libiio/build_):  
  
    $ iio_info  
    Library version: 0.8 (git tag: 6847e22)  
    Unable to create IIO context  
  
  
If you are running an application, and want to find out:  
  
    $strace -ofoo iio_info  
    Library version: 0.8 (git tag: 6847e22)  
    Unable to create IIO context  
    $ grep -e ^open  foo | grep libiio  
    open("./tls/x86_64/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)  
    open("./tls/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)  
    open("./x86_64/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)  
    open("./libiio.so.0", O_RDONLY|O_CLOEXEC) = 3  
    analog@imhotep:~/github/libiio/build$ **ls -l ./libiio.so.0  
    lrwxrwxrwx 1 analog analog 13 Nov 15 10:36 ./libiio.so.0 -> libiio.so.0.8  
    analog@imhotep:~/github/libiio/build$ **ls -l ./libiio.so.0.8  
    -rwxr-xr-x 1 analog analog 408432 Nov 15 10:36 ./libiio.so.0.8  
  


This found a version in the same directory.  
  

    $ strace -ofoo iio_info  
    Library version: 0.8 (git tag: 6847e22)  
    Unable to create IIO context  
    $ grep -e ^open  foo | grep libiio  
    open("./tls/x86_64/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)  
    open("./tls/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)  
    open("./x86_64/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)  
    open("./libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)  
    open("/usr/lib/x86_64-linux-gnu/libiio.so.0", O_RDONLY|O_CLOEXEC) = 3  
    $ ls -l /usr/lib/x86_64-linux-gnu/libiio.so.0  
    lrwxrwxrwx 1 root root 13 Nov  9 21:05 /usr/lib/x86_64-linux-gnu/libiio.so.0 -> libiio.so.0.8  
    $ ls -l /usr/lib/x86_64-linux-gnu/libiio.so.0.8  
    -rw-r--r-- 1 root root 408432 Nov 15 10:36 /usr/lib/x86_64-linux-gnu/libiio.so.0.8  
  

This found the version in ___/usr/lib/x86_64-linux-gnu/libiio.so.0___.


### Cross-compilation  
  
  
If you want to _cross-compile_ libiio, you can do so by passing the corresponding toolchain information file to _cmake_. For instance, to cross-compile using a toolchain built by _Buildroot_ (in _~/libiio_):  
  

    $ cmake -DCMAKE_TOOLCHAIN_FILE=${TOOLCHAIN_PATH}/usr/share/buildroot/toolchainfile.cmake .  
    $ make all  
    $ sudo make install DESTDIR=${TOOLCHAIN_PATH}  
  
  
Set the ___${TOOLCHAIN_PATH}___ environment variable (or replace it) to the root folder of your toolchain.  
  
  
For examples of different programs using the libiio API, have a look in the _tests/_ and _examples/_ subfolders.

### Building on Windows  
  
The instructions for building libiio with _Visual Studio_ are available [here](http://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/building_libiio_for_windows)  


## Enabling IIOD USB Backend  

In order to use the libIIO USB Backend,  support must be built into _IIOD_. 
A simple check is shown below:  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info1.PNG" width="350" />  
  

    $ iiod -F foo  
    ERROR: IIOD was not compiled with USB support  


In this case _LibIIO_ / _IIOD_ needs to be built with _USBD_ support. (__WITH_IIOD_USBD__)

If all the dependencies are met, the USB Backend is built automatically.
However the __WITH_IIOD_USBD__ option is only available under certain conditions.
 
In the _cmake_ log, if you see:  

    Check size of struct usb_functionfs_descs_head_v2 - failed
 
...your kernel itself is probably recent enough, your kernel headers are too old.
 
The fix:
  - Download the file: https://raw.githubusercontent.com/torvalds/linux/master/include/uapi/linux/usb/functionfs.h 
  - And place it in /usr/include/linux/usb/functionsfs.h, overwriting the old one.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info1.PNG" width="350" />   
  

    $ cd /usr/include/linux/usb  
    $ rm functionfs.h  
    $ wget https://raw.githubusercontent.com/torvalds/linux/master/include/uapi/linux/usb/functionfs.h  
  
  
### Rebuild LibIIO  
  
    $ cd /usr/local/src  
    $ git clone https://github.com/analogdevicesinc/libiio.git  
    $ cd /usr/local/src/libiio/  
    $ git clean -d -f -x  
    $ cmake .  
    $ make  
    $ sudo make install  
  

## USB Device Mode Kernel Support  
  
In order to use the _libIIO USB Backend_, the target must support _USB Device Mode_.

Kernel compiled with _USB UDC Gadget_ support.  
  
<table><tr><td><pre>                                            
CONFIG_USB_CHIPIDEA=y
CONFIG_USB_CHIPIDEA_UDC=y
<b>CONFIG_USB_GADGET=y</b>
CONFIG_USB_GADGET_XILINX=y
<b>CONFIG_USB_CONFIGFS=y</b>
<b>CONFIG_USB_CONFIGFS_F_FS=y</b>
</pre></td></tr></table>

## Starting IIOD with USB Support  
  * [iiod-usb.conf](http://swdownloads.analog.com/cse/share/iiod-usb.conf)  
  
Copy (and replace) _iiod.conf_ upstart script into _/etc/init_  

## Testing  
  
If everything works out well the USB context should be included in the available context list (e.g. in _~/devel/pshare/iiod_usb_).  
  
    $ iio_info -s  
    Library version: 0.10 (git tag: c95ff6a)  
    Compiled with backends: local xml ip usb  
    Available contexts:  
        0: Local devices [local:]  
        1: 0456:b671 (Analog Devices Inc. Generic USB IIOD), serial=00000000 [usb:1.36.0]  
  


## Documentation  
  
### API reference  
  
An automatically generated documentation of the API can be found here: [[http://analogdevicesinc.github.com/libiio/]]

### Libiio internals  

See the dedicated page: [About libiio](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio-internals)  

## libiio Examples  
  
### libiio - AD9361&trade; IIO streaming example  
 
[ad9361-iiotream.c](https://github.com/analogdevicesinc/libiio/blob/master/examples/ad9361-iiostream.c) | Configures the AD9361 transceiver, receives samples, processes them and sends them back out.  
  
<br>  
#### [Next- IIO](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio)
#### [Return to Table of Contents](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#Table-of-Contents)
__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki)__
  
__[Return to Arrow Highspeed Converter Platforms Home](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#arrow-high-speed-converter-platforms-featuring-technology-from-analog-devices--intel-psg)__  
  
<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

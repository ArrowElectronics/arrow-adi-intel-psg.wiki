___In Progress___  

### What is libiio? ###  


_libiio_ is a library that has been developed by Analog Devices to ease the development of software interfacing Linux [Industrial I/O (IIO)](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio) devices.

The library abstracts the low-level details of the hardware, and provides a simple yet complete programming interface that can be used for advanced projects.

The library is composed by one high-level API, and several backends:
  * the "local" backend, which interfaces the Linux kernel through the sysfs virtual filesystem,
  * the "network" backend, which interfaces the ''iiod'' server through a network link.

The IIO Daemon (IIOD) server is a good example of an application that uses //libiio//. It creates a libiio context that uses the "local" backend, and then share it on the network to any client application using the "network" backend of libiio and connected to the server.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/libiio_diagram.png" width="400" />
  
  

====== Network Backends ======

If you just want to use libiio and iiod, which may be on a pre-compiled image - there are many places you can stream data to.
  * [[./libiio/clients/matlab_simulink|MATLAB and Simulink]]
  * [[./libiio/clients/Visual Analog|Visual Analog]]
  * [[../../tools-software/linux-software/iio_oscilloscope|IIO oscilloscope for Windows]]
  * [[../../tools-software/linux-software/gnuradio|GNU Radio]]
====== Where to get libiio? ======

======  ======
{{page>:resources:eval:user-guides:ad-fmcomms2-ebz:downloads#download_libiio}}


====== How to build it? ======

===== Building on the Linux/Zynq Target =====

Check out how to [[/resources/tools-software/linux-software/zynq_images#staying_up_to_date|stay up to date]]. This will check out and build the latest version.

===== Building on the Linux Host Target =====

Building libiio is pretty straightforward.

The first step is to fetch the dependencies, which as of now is only libxml2.
On a Debian-flavoured GNU/Linux distribution, like Ubuntu for instance:
<xterm>rgetz@pinky:~$ **sudo apt-get install libxml2 libxml2-dev bison flex libcdk5-dev cmake**</xterm>

Depending on the backend (how you want to attach the IIO device), you may need at least one of:
<xterm>rgetz@pinky:~$ **sudo apt-get install libaio-dev libusb-1.0-0-dev libserialport-dev libxml2-dev libavahi-client-dev doxygen graphviz**</xterm>

Then, you can clone the GIT repository:
<xterm>rgetz@pinky:~$ **git clone https:%%//%%github.com/analogdevicesinc/libiio.git**</xterm>

Finally, in the ''libiio/'' directory,
<xterm>rgetz@pinky:~/libiio$ **cmake ./**
rgetz@pinky:~/libiio$ **make all**
rgetz@pinky:~/libiio$ **sudo make install**
</xterm>

This will build and install ''libiio'' to ''/usr''. Note that it is possible to install to a different location by setting the PREFIX variable.

To build iio oscilloscope you'll have to make sure libiio directories can be found, one way to do this given it installed to /usr/lib is add it to your sessions PATH:
<xterm>
/libiio$ PATH=/usr/lib/:$PATH
</xterm>

==== Understanding which libiio is being used ====

During development, sometimes it can be a puzzle which version of libiio is being used. An easy way to tell is to do something like:

<xterm>
analog@imhotep:~/github/libiio$ **git describe --tags**
v0.8-13-g6847e22
</xterm>

To check what is running:

<xterm>
analog@imhotep:~/github/libiio/build$ **iio_info**
Library version: 0.8 (git tag: 6847e22)
Unable to create IIO context
</xterm>

If you are running an application, and want to find out:
<xterm>
analog@imhotep:~/github/libiio/build$ **strace -ofoo iio_info**
Library version: 0.8 (git tag: 6847e22)
Unable to create IIO context
analog@imhotep:~/github/libiio/build$ **grep -e ^open  foo | grep libiio**
open("./tls/x86_64/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)
open("./tls/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)
open("./x86_64/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)
open("./libiio.so.0", O_RDONLY|O_CLOEXEC) = 3
analog@imhotep:~/github/libiio/build$ **ls -l ./libiio.so.0**
lrwxrwxrwx 1 analog analog 13 Nov 15 10:36 ./libiio.so.0 -> libiio.so.0.8
analog@imhotep:~/github/libiio/build$ **ls -l ./libiio.so.0.8**
-rwxr-xr-x 1 analog analog 408432 Nov 15 10:36 ./libiio.so.0.8
</xterm>

This found a version in the same directory.

<xterm>
analog@imhotep:~$ **strace -ofoo iio_info**
Library version: 0.8 (git tag: 6847e22)
Unable to create IIO context
analog@imhotep:~$ **grep -e ^open  foo | grep libiio**
open("./tls/x86_64/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)
open("./tls/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)
open("./x86_64/libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)
open("./libiio.so.0", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory)
open("/usr/lib/x86_64-linux-gnu/libiio.so.0", O_RDONLY|O_CLOEXEC) = 3
analog@imhotep:~$ **ls -l /usr/lib/x86_64-linux-gnu/libiio.so.0**
lrwxrwxrwx 1 root root 13 Nov  9 21:05 /usr/lib/x86_64-linux-gnu/libiio.so.0 -> libiio.so.0.8
analog@imhotep:~$ **ls -l /usr/lib/x86_64-linux-gnu/libiio.so.0.8**
-rw-r--r-- 1 root root 408432 Nov 15 10:36 /usr/lib/x86_64-linux-gnu/libiio.so.0.8
</xterm>

This found the version in ''/usr/lib/x86_64-linux-gnu/libiio.so.0''.


===== Cross-compilation =====

If you want to cross-compile libiio, you can do so by passing the corresponding toolchain information file to cmake. For instance, to cross-compile using a toolchain built by Buildroot:
<xterm>rgetz@pinky:~/libiio$ **cmake -DCMAKE_TOOLCHAIN_FILE=${TOOLCHAIN_PATH}/usr/share/buildroot/toolchainfile.cmake .**
rgetz@pinky:~/libiio$ **make all**
rgetz@pinky:~/libiio$ **sudo make install DESTDIR=${TOOLCHAIN_PATH}**
</xterm>

Set the ${TOOLCHAIN_PATH} environment variable (or replace it) to the root folder of your toolchain.

For examples of different programs using the libiio API, have a look in the
tests/ and examples/ subfolders.

===== Building on Windows =====

The instructions for building libiio with Visual Studio are available here:
http://wiki.analog.com/resources/tools-software/linux-software/building_libiio_for_windows

====== Enabling IIOD USB Backend ======

In order to use the libIIO USB Backend - support must be built into IIOD. 
A simple check is shown below:

<WRAP box bggreen><wrap info>This specifies any shell prompt running on the target</wrap>
<xterm>
root@analog:~# **iiod -F foo**
ERROR: IIOD was not compiled with USB support.
</xterm></WRAP>

In this case LibIIO / IIOD needs to be built with USBD support. (WITH_IIOD_USBD)

If all the dependencies are met, the USB Backend is built automatically.
However the 'WITH_IIOD_USBD' option is only available under certain conditions.
 
In the log of cmake, if you see:
//Check size of struct usb_functionfs_descs_head_v2 - failed//
 
Although your kernel itself probably is recent enough, your kernel headers are too old.
 
The fix:
  - Download the file: https://raw.githubusercontent.com/torvalds/linux/master/include/uapi/linux/usb/functionfs.h 
  - And place it in /usr/include/linux/usb/functionsfs.h, overwriting the old one.

<WRAP box bggreen><wrap info>This specifies any shell prompt running on the target</wrap>
<xterm>
root@analog:~# cd /usr/include/linux/usb
root@analog:/usr/include/linux/usb# rm functionfs.h
root@analog:/usr/include/linux/usb# wget https:<nowiki>//</nowiki>raw.githubusercontent.com/torvalds/linux/master/include/uapi/linux/usb/functionfs.h
</xterm></WRAP>


==== Rebuild LibIIO ====

  - cd /usr/local/src
  - git clone https://github.com/analogdevicesinc/libiio.git
  - cd /usr/local/src/libiio/
  - git clean -d -f -x
  - cmake .
  - make 
  - sudo make install


===== USB Device Mode Kernel Support =====

In order to use the libIIO USB Backend, the target must support USB Device Mode.

Kernel compiled with USB UDC Gadget support.

<xterm>
CONFIG_USB_CHIPIDEA=y
CONFIG_USB_CHIPIDEA_UDC=y
**CONFIG_USB_GADGET=y**
CONFIG_USB_GADGET_XILINX=y
**CONFIG_USB_CONFIGFS=y**
**CONFIG_USB_CONFIGFS_F_FS=y**
</xterm>

===== Starting IIOD with USB Support =====

<WRAP round download 100%>
  * [[http://swdownloads.analog.com/cse/share/iiod-usb.conf|iiod-usb.conf]]
</WRAP>

Copy (and replace) iiod.conf upstart script into /etc/init

===== Testing =====

If everything works out well the USB context should be included in the available context list.
 
<code>
michael@mhenneri-D04:~/devel/pshare/iiod usb$ iio_info -s
Library version: 0.10 (git tag: c95ff6a)
Compiled with backends: local xml ip usb
Available contexts:
	0: Local devices [local:]
	1: 0456:b671 (Analog Devices Inc. Generic USB IIOD), serial=00000000 [usb:1.36.0]
</code>

====== Documentation ======

===== API reference =====

An automatically generated documentation of the API can be found here: [[http://analogdevicesinc.github.com/libiio/]]

===== Libiio internals =====

See the dedicated page: [[resources:tools-software:linux-software:libiio_internals|About libiio]].
====== libiio Examples ======

===== libiio - AD9361 IIO streaming example =====
^  Source  ^ Description ^
| [[https://github.com/analogdevicesinc/libiio/blob/master/examples/ad9361-iiostream.c|ad9361-iiostream.c]] |Configures the AD9361 transceiver, receives samples,
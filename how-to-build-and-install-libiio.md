___In progress___

### Building on the Linux Host Target  

Building libiio is pretty straightforward.

The first step is to fetch the dependencies, which as of now is only _libxml2_.
On a Debian-flavoured GNU/Linux distribution, like __Ubuntu__ for instance:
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

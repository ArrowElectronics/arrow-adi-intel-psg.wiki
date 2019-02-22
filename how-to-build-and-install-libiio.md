___In progress___

### Building on the Linux Host Target  

Building libiio is pretty straightforward.

The first step is to fetch the dependencies, which as of now is only _libxml2_.
On a Debian-flavoured GNU/Linux distribution, like __Ubuntu__ for instance:  

    $ sudo apt-get install libxml2 libxml2-dev bison flex libcdk5-dev cmake  
  

Depending on the backend (how you want to attach the IIO device), you may need at least one of:  
  
    $ sudo apt-get install libaio-dev libusb-1.0-0-dev libserialport-dev libxml2-dev libavahi-client-dev doxygen graphviz  
  

Then, you can clone the GIT repository:  
    
    $ git clone https:%%//%%github.com/analogdevicesinc/libiio.git  


Finally, in the __libiio/__ directory  
  
    $ cmake ./  
    $ make all    
    $ sudo make install  


This will build and install _libiio_ to _/usr_.  Note that it is possible to install to a different location by setting the PREFIX variable.

To build iio oscilloscope you'll have to make sure _libiio_ directories can be found, one way to do this given it installed to _/usr/lib_ is add it to your sessions _PATH_:  
  
    $ PATH=/usr/lib/:$PATH  


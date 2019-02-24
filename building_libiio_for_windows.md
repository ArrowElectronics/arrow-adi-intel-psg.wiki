# Building libiio in Visual Studio  

 
* _Libiio_ can be built using the [CMake](http://www.cmake.org) build system.  
Download CMake: [[http://www.cmake.org/download/]]

* To build _libiio_ under Windows, you will need the [libxml2](http://xmlsoft.org) DLL as well.  
Optionally, for __USB__ support, you will need the [libusb](http://libusb.info) DLL; and for __UART__ support, you will need the [liberialport](http://sigrok.org/wiki/Libserialport) DLL.  
For convenience, a ___ZIP___ containing precompiled DLLs of those libraries can be downloaded here: http://swdownloads.analog.com/cse/build/libiio-win-deps.zip

* Launch _CMake_, and specify the location of the source code and the directory where the build will occur.  
Enable the __Grouped__ and __Advanced__ options (optional).  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/cmake-configure.png" width="600" vspace="30" hspace="20" />  
  
  
* Then click on **Configure**.  
_CMake_ will ask you what generator to use for the project. Select **Use default native compilers** and the generator that matches your version of Visual Studio.  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/cmake-generator.png" width="600" vspace="30" hspace="20" />   
  
<br>  

* _CMake_ will most likely throw an error, as the [libxml2](http://xmlsoft.org) library is not in the compiler's default search paths:  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/cmake-libxml2-1.png" width="600" vspace="30" hspace="20" />   

  
* Set the correct paths to **LIBXML2_INCLUDE_DIR**, **LIBXML2_LIBRARIES** and **LIBXML2_XMLLINT_EXECUTABLE** as shown below. Then, click again on **Configure**; the errors should disappear.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/cmake-libxml2-2.png" width="600" vspace="30" hspace="20" />   
    
  
* Click on **Generate**.  
Now, _CMake_ generated a Visual Studio solution file in the build directory, named ___iio.sln___. You can open this file with Visual Studio to build the project.  
<br><br>  
  
__[Return to Libiio section](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio)__  
  
<br>  

<table><tr><td border="0"><i>Information from this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

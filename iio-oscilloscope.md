# IIO OSCILLOSCOPE

## About

The ADI _IIO Oscilloscope&trade;_ is an example application, which demonstrates how to interface different evaluation boards from within a Linux system.  The application supports plotting the captured data in four different modes: _time domain_, _frequency domain_, _constellation_ and _cross-correlation_. The application also allows viewing and modifying several settings of the evaluation board's devices.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iioscope_icon.png" />


## Installation

Download _IIO Oscilloscope&trade;_ for _Windows_ or _Linux_ versions from this web site: 
 https://github.com/analogdevicesinc/iio-oscilloscope/releases  

***Note 1:  It is recommended to use the 0.10 release.***

***Note 2:  IIO Oscilloscope&trade; is already pre-installed in the VM.***  

### Linux  

To build on a host, you **must**:
- make sure the following libraries are installed. This list is maintained in the [adi_update_tools.sh] shell script, and can be copied/pasted to most Debian based distributions. For others - make sure they are installed, or the below steps will not work. If you are not sure how to do this - consult your distribution documentation.  
  
        $ apt-get -y install libglib2.0-dev libgtk2.0-dev libgtkdatabox-dev libmatio-dev libfftw3-dev libxml2 libxml2-dev bison flex libavahi-common-dev libavahi-client-dev libcurl4-openssl-dev libjansson-dev cmake libaio-dev  
  
 
- ___build___ and ___install___ the _libiio_ library, by following these [how_to_build_it_instructions](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/how-to-build-and-install-libiio). Make sure to do the final ___make install___  
- ___build___ and ___install___ the [libad9361-iio](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libad9361iio-fmcomms5-ebz-multichip-sync) library.  
- download the source  
  
    $ git clone https://github.com/analogdevicesinc/iio-oscilloscope.git  
    $ cd iio-oscilloscope  
    $ git checkout origin/master  
  
Or, [download a zip](https://github.com/analogdevicesinc/iio-oscilloscope/archive/master.zip), and uncompress it:    
  
    $ wget https://github.com/analogdevicesinc/iio-oscilloscope/archive/master.zip  
    $ unzip master.zip    
    $ cd iio-oscilloscope  
  
- and run ___make___ and ___make install___.   If you did not do a ___make install___ of the _libiio_, the _libiio_ install location needs to be set in your path ie:  
  
    PATH=/usr/lib:$PATH  
  
or else the error _Package libiio not found.._ will occur:  
  
    $ make -j 4  
    $ sudo make install  
  

- if you don't want to do a _make install_ (sometimes I don't), you will need to make sure that the most recently built shared libraries can be found, by setting the [LD_LIBRARY_PATH](http://tldp.org/HOWTO/Program-Library-HOWTO/shared-libraries.html#AEN77) environmental variable.  
  
    $ export LD_LIBRARY_PATH=./  
  
otherwise you may get an error like this:  
  
    $ ./osc  
    ./osc: error while loading shared libraries: libosc.so: cannot open shared object file:  
    No such file or directory  
  
Or, worse case, when you are debugging things, you will see your modified source code, but it will be running/executing the older shared shared object which was loaded (since it didn't find things in the library path).  
 
### macOS  

For macOS install libiio and _libad9361_ from source or using pkg's on the associated release pages.

[libad9361](https://github.com/analogdevicesinc/libad9361-iio/releases)  
[libiio](https://github.com/analogdevicesinc/libiio/releases)  

Then using _brew_ install _IIO-Scope_:  
  
    brew install --HEAD tfcollins/homebrew-formulae/i-i-o-oscilloscope  
  
## User Guide
### Launching the application

To start the _IIO Oscilloscope&trade;_, open up the start menu of your system and search for ___IIO Oscilloscope___. E.g. if you are using a Ubuntu Linux system move your mouse cursor to the left side of your screen and _Dash home_ button and in the search box type

    IIO Oscilloscope  


  - Settings -> Connect and enter the IP address in the popup window, and _Refresh_.  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/connect.png" width="250" hspace="40" vspace="20" />  

This will populate the iio devices available. Click _OK_.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iio_devices.png" width="400" hspace="40" vspace="20"/> 

### Using the application

When _IIO Oscilloscope&trade;_ is processing a command, it goes grey indicating a _busy_ status.

#### Main Window


Each plugin (or tab) can be detached from the main window simply by clicking on the button placed on the right side of the name of the plugin. Close the detached window to attach the plugin back to the main window.  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/plugin_disconnect_button.png" width="300" hspace="40" vspace="20"/>

The Main Window is designed to display a configuration panel (plugin) for each device recognized by the system. Additional plugins will be loaded for device debugging and monitoring purposes such as:

#### DMM Tab/Plugin  

The **DMM** Plugin: The Digital Multimeter continuously displays device specific data once the start button is activated.
  * **Device** tab: Displays the list of all available devices.
  * **Active channels** tab:Displays the list of channels that belong to the enabled devices. All channels can be enabled simultaneously by using the ___All Channels___ button.
  * **Right side** tab: Displays data readings of the _enabled_ channels in __Active__ channels tab.  <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dmm_plugin.png" width="500" hspace="20" vspace="20" />


#### Debug Tab/Plugin

**Debug** Plugin: Is a tool for device debugging. Since _normal_ users should not be doing this, features on this tab may not work unless you have started the _osc_ application as root (try __sudo osc__ in a terminal).

  * **Device Selection:** Sets the active device. Once a device is selected any other information displayed in the plugin is related to this particular device.
  * **IIO Device Attributes:** Allows Read/Write operation for the attributes of a device.
  * **Register:** Provides low level access to the registers of the device.
    * **Detailed Register Map:** When enabled it displays a graphical representation of a register and groups the bits by their functionality. When disabled the newly displayed option (_Register Map Type_) allows the selection of the register map to be used. _SPI_ registers refer to the internal registers of the device while the _AXI Core_ registers belong to the _HDL core_ associated with the device.
    * **Enable AutoRead:** When enabled it allows the register to be read automatically as the register address changes.
    * **Address:** The address of the register.
    * **Value:** The value of the register at the given address.  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/debug_plugin.png" width="400" hspace="40" vspace="20"/>


#### Hardware Specific Tab/Plugins  

There may be hardware specific plugins/tabs, specific to the platform you are running on. Here are a few:


## Capture Window  

The Capture Window is where device data is displayed.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/osc_plot_window.png" width="500" hspace="40" vspace="20"/>

<!-- For Window version Only
  * **Capture Window Settings**
    * **Plot Title:** Click ___Edit->Plot Title___ to 
    * **Show Settings:** Click ___View->Show Settings___ to 
  * **Menu** (Along top of the _capture/plot_ window).
    * **File**
      * **Save As :** Saves data to file.
      * **Quit :** Close the _capture/plot_ window
    * **Edit**
      * **Plot Title :** Change the name of the window.
    * **View**
      * **Show Settings :** show/hide all settings in the left panel and allow the plot to fill the entire window.
      * **Full Screen :** Will make the window full screen.

-->

  * **Settings**
    * **Device list:** Lists all available ADCs and the corresponding channels. It allows selecting the channels to be displayed.
    * **Plot type**
      * **Time domain:** Plots the signal in the time domain. Displays the raw samples.
        * **Sample count:** Selects the number of samples for time domain, constellation and cross-correlation plotting
        * **Graph Type:** Selects the type of all graphs: lines or dots.
      * **Frequency domain:** Plots the signal in the frequency domain. Performs an _FFT_ on the signal and displays it.
        * **FFT size:** Selects the size of the _FFT_ for frequency domain plotting
        * **FFT Average:** Selects the average weight to be applied to the _FFT_ samples.
        * **PWR Offset:** Selects the offset of the _FFT_ graph.
      * **Constellation:** Plots the signal as a constellation plot. The _I-channel_ will be plotted on the _X-axis_ and the _Q-channel_ on the _Y-axis_.
        * **Sample count:** Selects the number of samples for time domain, constellation and cross-correlation plotting
        * **Graph Type:** Selects the type of all graphs: lines or dots.
      * **Cross Correlation:** Plots the signal as a cross-correlation plot.
        * **Sample count:** Selects the number of samples for time domain, constellation and cross-correlation plotting
        * **Graph Type:** Selects the type of all graphs: lines or dots.
    * **Info** 
      * **Markers :** Displays marker measurements.
      * **Devices :** Displays Device info (sample rate)
  * **Plot Options/Icons** (along top of window)
    * **Capture/stop :** Starts or stops the data capture.
    * **Zoom In :** Zooms in on a region of the plot.
    * **Zoom Out :** Zooms out from a region of the plot.
    * **AutoZoom :** Zooms automatically for the signal to fit the screen.
    * **Save As :** Saves data to file.
    * **FullScreen :** Enters/leaves fullscreen.
    * **Auto scale :** When enabled the visible area will automatically be re-scaled to fit the entire plot.
    * **Show grid :** Shows or hides the grid in the plot window.
    * **Y Max :** Adjusts the upper limit of the vertical axis when **Auto scale** is disabled. 
    * **Y Min :** Adjusts the lower limit of the vertical axis when **Auto scale** is disabled.
    * **New Plot :** Creates a new plot of the same type.

### Activating Markers 

Markers are used for plot data measurement in when looking in the frequency domain or cross correlations. To activate the markers right click on the plot and select from the marker menu the type of marker you want to enable. Make sure the capture process is running and the appropriate domain is selected in order to enable the markers properly. The following types of markers are available:
  * FFT domain (1 channel enabled): _Peak_, _Fixed_ and _Single Tone_ markers. 
  * FFT domain (2 channels enabled): _Peak_, _Fixed_, _Single Tone_ and _Image markers_. 
  * Constellation: _Peak marker_.
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/markers_menu.png" width="250" />  

The enabling of a marker will display a set of 5 markers by default. You can add more markers by selecting __Add Marker__ from the marker menu and remove some by selection __Remove Maker__.

_Fixed_ markers are designed to have their position moved by the user. Once the fixed markers are visible on the plot _right click_ on the marker symbol and while holding the right button pressed move the mouse to the desired location on the plot and release the right button.

To disable the markers select __Markers Off__ from the __marker__ menu.

<br><br>

### Saving Captured Data
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/osc_saveas_window.png" width="400" vspace="40"/>  
 

Once the data is captured, it can be saved using one of the following formats: 
  * Agilent VSA
  * .csv
  * .mat
  * .png


Click on __File→Save As__ to open the dialog needed to save the data. 

<br><br>  


### Channel Settings  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/channel_settings_menu.png" width="250" />  

  - Simple math operation can be applied to the channel data. Right click on the name of a channel listed in the __Device list__ and select __Math Settings__ to open the menu with the math operations.
  - The graph color associated with the channel can be modified. Right click on the name of the channel and select __Color Settings__ to open a color selection panel that will allow you to pick the desired color.


The settings can be applied only in _Time domain_.  
<br><br>  
 
### Trigger settings  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/trigger_settings.png" width="250" />  

In time domain, it is possible to select a capture channel as the trigger source of the oscilloscope.
To do so, right-click on the name of the device used for capture, and select **Trigger settings**.
The pop-up window that will open will allow you to configure the channel used for the trigger, as well as the _trigger level_ and _edge_.

## Provided Waveforms

Several waveforms are provided with the application for demonstration purposes, which can be loaded into different devices.  However, these are generally not meant for _transceiver characterization_ or _demodulation_.  If you want to do such tasks, we would recommend creation of your own waveforms from tools such as [MATLAB](https://wiki.analog.com/resources/eval/user-guides/ad-fmcomms2-ebz/software/basic_iq_datafiles).

## Source code 

### Files

The source code for the entire application is at [github](https://github.com/analogdevicesinc/iio-oscilloscope). You can ask questions about it on the [EngineerZone](http://ez.analog.com/community/linux-device-drivers).

### Internals

If you want to make your own plugin, please refer to the [Internals](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio-internals) page.

<!-- need intelpsg links.  adi provide xilinx links here #### More Information -->

<u><b>Need Help?</b></u>  
- [Analog Devices Linux Device Drivers Help Forum](http://ez.analog.com/community/linux-device-drivers/linux-software-drivers)  
- [Ask a Question](http://ez.analog.com/discussion/create!input.jspa?containerType=14&containerID=2076)  

#### [Next- IIO](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio)
#### [Return to Table of Contents](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#Table-of-Contents)
__[Return to Arrow High-Speed Converter Platforms](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#arrow-high-speed-converter-platforms-featuring-technology-from-analog-devices--intel-psg)__
  
<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

  
[adi_update_tools.sh]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/adi_update_tools.sh> 
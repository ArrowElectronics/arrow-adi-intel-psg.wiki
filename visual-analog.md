___IN PROGRESS___

# IIO Plugin for Visual Analog  

## About  

IIO Plugin is a [Visual Analog&trade;](http://www.analog.com/en/design-center/advanced-selection-and-design-tools/interactive-design-tools/visualanalog.html) component designed to create a communication channel between Visual Analog and the evaluation board attached to an embedded platform for the purpose of streaming data from the ADCs available on the board. The plugin can be used in conjunction with signal analysis components provided by _Visual Analog&trade;_ in order to evaluate the performance of the board.

## Installation  

The _IIO plugin_ depends on the [libiio](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio) library which needs to be installed separately in order for the plugin to work.  

## Downloads  

  * [IIO Plugin installer (old)](http://swdownloads.analog.com/cse/va/VA_IIOPluginSetup.exe)  
  * [IIO Plugin for Visual Analog](https://wiki.analog.com/_media/resources/tools-software/linux-software/libiio/clients/va_iiopluginsetup.zip)

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info3.PNG" width="750" />  
  
## Setup  
  
In order to establish the connection between the host PC and the target, there are several steps you need to follow on both sides.  
  
Target side:
  - Make sure the latest version of _libiio_ is installed on target by following these [instructions](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio#how-to-build-it)

  - Determine the IP address of the target by typing __ifconfig__ in a terminal/console.  

PC side:
  - Install [Visual Analog&trade;](http://www.analog.com/en/design-center/advanced-selection-and-design-tools/interactive-design-tools/visualanalog.html) on your system.  
  - Run the _Visual Analog&trade; IIO Plugin_ installer available in the  [Downloads](#downloads) section.
  - Fill the **Server IP Address** field of the plugin configuration panel with the IP address of the target.  
  

## User Guide  
  * Run [Visual Analog&trade;](http://www.analog.com/en/design-center/advanced-selection-and-design-tools/interactive-design-tools/visualanalog.html).
  * Choose **Blank Canvas** as a template.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/va_new_canvas.png" width="600" hspace="40" vspace="20" />  

  * To use the plugin, drag the **IIO Client** element onto the canvas surface. The element can be found on the left side of the screen, in the **Components** tree view, under the **Board Interfaces** category.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/va_plugin_component_select.png" width="400" hspace="70" vspace="30" />  

  * Click on the **Settings** icon of the component to bring up the configuration panel of the plugin.  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/va_plugin_component_layout.png" width="150" hspace="100" vspace="30" />  

  * Set the **IP Address** field in the **Server** section with the network address of the remote device and click the **Connect** button.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/va_plugin_connect.png" width="400" hspace="50" vspace="30" />  

  * A successful network connection to the remote target will make the **Data** section of the configuration panel become active. There are a number of configurations that can be made through the plugin:
    * **Device**: Allows choosing between _IIO ADC_ devices available on the remote target.
    * **Sample frequency (MHz)**: The sampling frequency that the ADC is configured with. Read only.
    * **Channels**:
      * **Channels**: Selected device channel name.
      * **Enable**: Whether data should be captured on this channel.
      * **Samples**: Number of samples to be captured every run.
      * **Test Enable**: Whether the _Test Modes_ should apply.
      * **Test Modes**: Allows choosing one of the test modes available for the device.
  * A click on the **OK** button will use the above properties to configure the device and then close the configuration panel. 
  * A click on the **Apply** button will configure the device immediately but keep the configuration panel open. 
  * A click on the **Cancel** button will close the configuration panel without configuring the device and without remembering the latest user changes.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/va_plugin_settings.png" width="400" hspace="50" vspace="30" />  


  * The component will be the data source of your signal chain. To connect it to output components, such as a _Graph_ or data-format components like an _Input Formatter_, use the right-side connectors of the component. You should use as many connectors as the number of channels enabled, otherwise the extra connectors will be invalidated (the grey square icon will turn white, and when the _Run_ or _Continuous Run_ buttons are pressed, the software will mark the lines as invalid using red crosses).  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/va_plugin_component_pins.png" width="150" hspace="100" vspace="30" />  

  * The default height of the component allows for a maximum of 4 connectors. In certain situations where a device has more channels, you can always resize the height of the component to get access to as many connectors as you need.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/va_plugin_extend_connectors.png" width="200" hspace="100" vspace="30" />  

<br>  
  
__[Return to libiio section](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio)__  
  
<br>  


<table><tr><td border="0"><i>Information from this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>


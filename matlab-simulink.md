# IIO System Object  

The **IIO System Object** is based on the [MATLAB System Objects&trade;](http://www.mathworks.com/help/comm/gs/what-are-system-objects.html) specification.  It is designed to exchange data over Ethernet with an ADI hardware system connected to an FPGA/SoC platform running the ADI Linux distribution. 

The **IIO System Object** is available in both _MATLAB_ and _Simulink_:
  * By calling it from a MATLAB script, it can be used for _HIL_ simulation of [MATLAB](http://www.mathworks.com/products/matlab/) targeting different ADI platforms.  
 
  * By incorporating it into a [MATLAB System Block&trade;](http://www.mathworks.com/help/simulink/ug/what-is-matlab-system-block.html), it can be used for _HIL_ simulation of [Simulink](http://www.mathworks.com/products/simulink/) models targeting different ADI platforms.  
 
The _IIO System Object_ is built upon the [libiio library](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio) and enables a MATLAB or Simulink model to:
  * Stream data to and from a target     
  * Control the settings of a target
  * Monitor different target parameters  

<!-- need an intelpsg picture here.  Below is presented a top level diagram showing the architecture of a system.-->


For more information about System objects, please refer to the MathWorks documentation on how to do [Stream Processing in MATLAB](http://www.mathworks.com/discovery/stream-processing.html)  

## Configuration File  
  
The configuration file for a device has the _.cfg_ extension and the name must match the device name set in the block's configuration dialog. It is a text file containing a set of fields that define the Linux drivers for the target device and the configuration channels that will be exposed by the Simulink block or MATLAB script. Entries in the configuration file can be commented by placing ___#___ at the beginning of a line. The following entries can be found in a configuration file:  
  * **data_in_device** - name of the Linux driver used for sending data to the device
  * **data_out_device** - name of the Linux driver used for reading data from the device
  * **ctrl_device** - name of the Linux driver used for controlling and monitoring the device
  * **channel** - defines a control/monitoring channel. A channel is defined by a sequence of parameters as follows _<channel name, channel type, Linux attribute, associated device>_  
      * _channel name_ - represents the name of the channel to be displayed on the corresponding Simulink block port
      * _channel type_ - can be either _IN_ or _OUT_
      * _Linux attribute_ - the Linux attribute that will be called to set/get data for the channel
      * _associated device_ - the device to which the Linux attribute is associated to. This parameter can have the values ___data_in_device___, ___data_out_device___ or ___ctrl_device___. The parameter is optional, if it isn't specified then it is implied to be ___ctrl_device___.  

Below is presented a configuration file example for the AD9361&trade;.

<table><tr><td><pre>
data_in_device = cf-ad9361-dds-core-lpc
data_out_device = cf-ad9361-lpc
ctrl_device = ad9361-phy
channel = RX_LO_FREQ,IN,out_altvoltage0_RX_LO_frequency,
channel = RX_SAMPLING_FREQ,IN,in_voltage_sampling_frequency,
channel = RX_RF_BANDWIDTH,IN,in_voltage_rf_bandwidth,
channel = RX1_GAIN_MODE,IN,in_voltage0_gain_control_mode,
channel = RX1_GAIN,IN,in_voltage0_hardwaregain,
channel = RX1_RSSI,OUT,in_voltage0_rssi,
channel = RX2_GAIN_MODE,IN,in_voltage1_gain_control_mode,
channel = RX2_GAIN,IN,in_voltage1_hardwaregain,
channel = RX2_RSSI,OUT,in_voltage1_rssi,
channel = TX_LO_FREQ,IN,out_altvoltage1_TX_LO_frequency,
channel = TX_SAMPLING_FREQ,IN,out_voltage_sampling_frequency,
channel = TX_RF_BANDWIDTH,IN,out_voltage_rf_bandwidth,
</pre></td></tr></table>

## Property Dialog for Simulink  
  
The input and output ports of the Simulink block corresponding to an _IIO System Object_ are defined through the properties dialog of the object's block, as well as through a configuration file that is specific to the targeted ADI device. The input and output ports are categorized as _data_ and _control_ ports. The _data ports_ are used to receive/transmit buffers of continuous data from/to the target system in a frame based processing mode, while the _control ports_ are used to configure and monitor different target system parameters. The number and size of the data ports are configured from the block's configuration dialog while the control ports are defined in the configuration file.

Below is presented an example of what an IIO System Object Simulink block looks like for the _AD9361&trade;_ device and what options can be configured from the block's properties dialog.  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ad9361_sys_obj.png" width="400" /><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/sys_obj_block_cfg.png" width="250" />   

  
The block's properties dialog contains the following parameters:
  * **IP address** - represents the IP address of the target platform. This can be found by typing <pre>$ ifconfig</pre> in a terminal on the Linux side
  * **Device name** - the name of the ADI device that block will communicate with. The name of the device determines the configuration file that will be associated with the block. The configuration file name and device name must be the same.
  * **Number of input data channels** - represents the number of input data ports that the block will have
  * **Input data channel size** - number of samples that an input data buffer will have
  * **Number of output data channels** - represents the number of output data ports that the block will have
  * **Output data channel size** - number of samples that an output data buffer will have    


## Downloads  
<table><tr><td>
In order to use the IIO System Object, your [MATLAB](http://www.mathworks.com/products/matlab/) license needs to include the following component:
  * __MATLAB (R2015a or higher version is required)__  
 
If you would like to use it in Simulink, your [MATLAB](http://www.mathworks.com/products/matlab/)  license needs to include the following component:  
  * Simulink  
  
Besides these, you need to have two things ready on your PC:
  * Microsoft Visual C++ 2013 Redistributable
  * A proper compiler for your MATLAB. (For example, _Microsoft Windows SDK_ is a good option.) And set it up using _mex -setup_ in the MATLAB command window.                                                      
</td></tr></table>

Before using the IIO System Object, the **libiio** library must be installed in the system. The installer for Windows can be found here:


**Windows libiio installer:**  
  * [ibiio Windows Installer](https://github.com/analogdevicesinc/libiio/releases) (the .exe file)

**Libiio source code:** 
  * [libiio source code](https://github.com/analogdevicesinc/libiio/tree/2014_R2)  


The IIO System object source code and example models can be found here:  


  * [IIO System Object](https://github.com/analogdevicesinc/libiio-matlab)
    * [iio_sys_obj.m](https://github.com/analogdevicesinc/libiio-matlab/blob/master/iio_sys_obj.m) is for Simulink
    * [iio_sys_obj_matab.m](https://github.com/analogdevicesinc/libiio-matlab/blob/master/iio_sys_obj_matlab.m) is for MATLAB
  * [Example models](https://github.com/analogdevicesinc/mathworks_tools/tree/master/hil_models)  



___NOTE:  The example models need to have either the source code of the IIO system object copied to the folder where the model resides or to have the path to the IIO System Object source code added to the MATLAB path.___   

## Setup  

In order to establish the connection between the host PC and the target, there are several steps you need to follow on both sides.

Target side:
  - Get the latest _libiio library_ by following the [instructions](http://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio#how_to_build_it). 

PC side:
  - Run the Windows _libiio installer_ provided in _Downloads_ section above, which will install all the dlls and dependencies on your PC.  
  - Find out the IP address of the target by typing ___ifconfig___ in a terminal on the Linux side
    - If used in _MATLAB_: Assign the IP address of the target to your object.
    - If used in _Simulink_: Open the _Simulink_ block and type the IP address of the target in the block. Please note even if the IP address in the System objects property window seems correct, it is a good idea to edit it and click ___Apply___ to avoid any caching issues.

### Next Generation System Objects  

Starting with _MATLAB R2018b_, ADI is transitioning to a new system object infrastructure based on collaboration with _MathWorks Inc_. 
<!-- contains zynq info.  need an altera chart The supported device breakdown and comparison with _MathWorks'_ own support is provided [here]([resources:eval:user-guides:matlab_iio_support|here]], along with some documentation. When installing the [[resources:eval:user-guides:ad-fmcomms2-ebz:software:matlab_bsp|latest board support package]], it also induces documentation. -->  
  
<br>  
  
__[Return to libiio section](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio)__  
  
<br>  

<table><tr><td border="0"><i>Information from this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

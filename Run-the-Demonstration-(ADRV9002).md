## Run the Demonstration

### Define the host PC IP address

A wired point to point connection between the host PC and the embedded target is required. Use the DHCP server utility to setup the host and target IP addresses. The target should be powered up for at least 30 seconds before the DHCP server utility is launched.

* Find the ___dhcp_server___ folder which contains the DHCP Server,
* Right-click the ___JESD204B\_Demo.bat___ file and select __Run As Administrator__ and agree to let it run (click _Yes_),
* Follow the instructions in the DHCP server command window until you arrive to the screen below and select the option that represents the appropriate Ethernet controller. 
**Note** You may need to keep pressing the "Enter" key until the "Ethernet" port shows up.

In the example below option _2_ is the correct choice:

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/raw/master/images/ethernet_connection.png" width="500" hspace="40"/><br>
* Wait until it starts listening

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/raw/master/images/ethernet_listening.png" width="500" hspace="40"/><br>
* IP address is allocated to the target

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/raw/master/images/ethernet_allocated.png" width="500" hspace="40"/>

<br />
<br />

### Launch IIO Oscilloscope

___Note:___ IIO Oscilloscope creates a .osc_profile.ini file in the home directory. The next time IIO Oscilloscope is opened, the existence of this file delays connection to the target. It is recommended to delete the .osc_profile.ini (if it exists) prior to launching IIO Oscilloscope.

<p>Launch IIO Oscilloscope </p>

Double click the IIO Oscilloscope application icon on the host Windows PC.

### Connect to the target

* Select the __Remote Devices__ option and enter the IP address __192.168.0.2__ and click the ___Refresh___ button..
* A successful connection results in discovery of the IIO devices. Press __OK__ to continue.  
__(Note that ***Refresh*** may have to be clicked more than once if the connection is not successful)__

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/settings_windows_adrv9001.png" width="400" hspace="40"/>

### Profile and Stream Configuration Settings

The IIO Oscilloscope includes option to configure stream and profile configurations to select the desired mode of operation for ADRV9002. Users can specify, through the GUI, the stream and profile configuration files to run on that device configuration.

ADRV9002 currently supports the following device configurations:
- [CMOS-CSSI 1-Lane](#CMOS-CSSI-1-Lane-mode)
- [CMOS-CSSI 4-Lane](#CMOS-CSSI-4-Lane-mode)

### CMOS-CSSI 1-Lane mode

Download the 1-Lane stream and profile configuration files from the following links respectively:
1. [Stream Configuration File (1-Lane)](https://datastormdaq.s3.us-east-2.amazonaws.com/Custom_1Lane_CMOS.bin)
2. [Profile Configuration File (1-Lane)](https://datastormdaq.s3.us-east-2.amazonaws.com/Custom_1Lane_CMOS.json)

- Click on the box under **Load Stream**

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_load_stream.png" width="600" hspace="40"/><br>

- Navigate to the folder where given configuration files above have been downloaded in the PC. Select the _Custom_1Lane_CMOS.bin_ stream configuration file and click **Open**.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_1lane_select_stream.png" width="600" hspace="40"/><br>

- Clear the error message. Press **Close**

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_stream_error.png" width="300" hspace="40"/><br>

- Click on the box under **Load Profile**

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_load_profile.png" width="600" hspace="40"/><br>

- Navigate to the folder where given configuration files above have been downloaded in the PC. Select the _Custom_1Lane_CMOS.json_ profile configuration file and click **Open**.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_1lane_select_profile.png" width="600" hspace="40"/><br>

- Clear the error message. Press **Close**

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_profile_error.png" width="300" hspace="40"/><br>

### CMOS-CSSI 4-Lane mode

Download the 4-Lane stream and profile configuration files from the following links respectively:
1. [Stream Configuration File (4-Lane)](https://datastormdaq.s3.us-east-2.amazonaws.com/Custom_4Lane_CMOS.bin) 
2. [Profile Configuration File (4-Lane)](https://datastormdaq.s3.us-east-2.amazonaws.com/Custom_4Lane_CMOS.json)

- Click on the box under **Load Stream**

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_load_stream.png" width="600" hspace="40"/><br>

- Navigate to the folder where given configuration files above have been downloaded in the PC. Select the _Custom_4Lane_CMOS.bin_ stream configuration file and click on **Open**.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_4lane_select_stream.png" width="600" hspace="40"/><br>

- Clear the error message. Press **Close**

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_stream_error.png" width="300" hspace="40"/><br>

- Click on the box under **Load Profile**

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_load_profile.png" width="600" hspace="40"/><br>

- Navigate to the folder where given configuration files above have been downloaded in the PC. Select the _Custom_4Lane_CMOS.json_ profile configuration file and click on **Open**.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_4lane_select_profile.png" width="600" hspace="40"/><br>

- Clear the error message. Press **Close**

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_profile_error.png" width="300" hspace="40"/><br>

### Receiver / Transmitter settings

Set the Local Oscillator for the receiver and transmitter to be 2400 MHz. Set the transmitter attenuation to -24 dB.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/rx_tx_settings.png" width="600" hspace="40"/><br>

### Transmit DDS Waveforms

The IIO Oscilloscope includes _Transmit_ / _Direct Digital Synthesis_ (DDS) waveform controls. Users specify, through the GUI, a selection of waveforms to be transmitted. 

## Transmit a One CW tone

* Select the __One CW Tone__ option in the _DDS mode_ pulldown menu
* Select an appropriate frequency. 10 kHz is suitable for the 1.92 MSPS sample rate.
* Select a _Scale_ of **-18 dB** (default)
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone_adrv9001.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage0_q__
* In the _Plot Type_ section select the __Time Domain__ mode
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot capture__ to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone_capture_adrv9001.png" width="800" hspace="40"/><br>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __16384 FFT Size__ and set Average to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__  
_(Note that your peak marker values may differ from those shown in the image.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone_fft_capture_adrv9001.png" width="800" hspace="40"/>

## Transmit Two CW tones

* Select the __Two CW Tones__ option in the _DDS mode_ pulldown menu
* Select appropriate frequencies. __10__ and __30 kHz__ are suitable choices.
* Select a Scale of **-18 dB** (default)
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones_adrv9001.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage_q__
* In the _Plot Type_ section select the __Time Domain__ mode
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot__ capture to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones_capture_adrv9001.png" width="800"  hspace="40"/>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __16384 FFT Size__ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones_fft_capture_adrv9001.png" width="800" hspace="40"/>

## Transmit Complex waveforms

* Select the __DAC Buffer Output__ option in the _DDS mode_ pulldown menu
* Select __qam16_20M__ waveform
* Select DAC Channels __voltage0__ and __voltage1__

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dac_buffer_output_adrv9001.png" width="400" hspace="40"/>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __4096 FFT Size__ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/qam16_20M_fft_capture_adrv9001.png" width="800" hspace="40"/>

Change the file selection to __LTE20__

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/lte20_fft_capture_adrv9001.png" width="800" hspace="40"/>

Change the file selection to __Tx_20MHz_245.76Msps_PeakScaling3.0dBFS_ETM1.1_PAR7.5db_Offset0MHz_4Carrier__

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/4carrier_fft_capture_adrv9001.png" width="800"  hspace="40"/>

### Software for the Python demonstration

_**NOTE**: This example is demonstrated with an internal loopback configuration enabled on both TX channels in ADRV9002._

There are a few software components that need to be installed in order to run this demonstration successfully:

#### Install Python 3.7

- Download [Python 3.7  ](https://www.python.org/ftp/python/3.7.9/python-3.7.9-amd64.exe) and run the installer

- A typical installation location will be C:\Users\username\AppData\Local\Programs\Python

- [Edit the Windows System PATH environment variable](https://datatofish.com/add-python-to-windows-path/) to add the path to the Python directory

- Edit the Windows System PATH environment variable to add the path to the Python\Scripts directory

#### Install PIP

- Use the [following instructions](https://phoenixnap.com/kb/install-pip-windows) to install PIP

#### Install LibIIO - API library for IIO

- Download and run the latest LibIIO installer from the GitHub releases page [here](https://github.com/analogdevicesinc/libiio/releases)

#### Install PyADI-IIO and matplotlib 

- Open a Windows CMD shell. 

        C:\Users\myuser> pip install pyadi-iio
        C:\Users\myuser> python -m pip install -U matplotlib
        C:\Users\myuser> python -m pip install -U scipy

#### Download Python source code

- Download the [python source code](https://github.com/ArrowElectronics/pyadi-iio/blob/2021_R1/examples/adrv9002_example.py) from the github repository

**NOTE**: Python script, by default, runs on a DDS mode configuration. To use any other TX modes available in the FPGA, use the variable TX_DAC_MODE as shown below and set the value according the instructions provided in the code comment.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_python_mode_sel.png" width="600" hspace="40"/><br>

- Run the Python source code. Open a Windows CMD shell

        C:\Users\myuser\pyadi-iio\examples> python adrv9002_example.py

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_python_terminal_output.png" width="500" hspace="40"/><br>

This capture shows a DDS single tone waveform with its I and Q components at a -10kHz frequency and a 0.9 scale value.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_python_waveform_output.png" width="500" hspace="40"/><br>

### Software for the C demonstration

_**NOTE**: This example is demonstrated with an internal loopback configuration enabled on both TX channels in ADRV9002._

**The C examples provided are only tested on a Linux environment as mentioned [here](https://github.com/ArrowElectronics/libiio/tree/master/examples#libiio-examples). The following example is demonstrated using the Arrow Ubuntu-64bit VM provided in the build prerequisites [here](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/prerequisites-for-developers#install-the-vm-and-software).**

There are a few software components that need to be installed in order to run this demonstration successfully:

#### Install LibIIO - API library for IIO

- Follow [this](https://wiki.analog.com/resources/tools-software/linux-software/libiio) tutorial to directly install LibIIO dependencies on the host machine.
#### Run the C programs
- Download the [C source code](https://github.com/ArrowElectronics/libiio/blob/2021_R1/examples/adrv9002-iiostream.c) from the github repository

**NOTE**: C program, by default, runs on a DDS mode configuration. To use any other TX modes available in the FPGA, use the variable TX_DAC_MODE as shown below and set the value according the instructions provided in the code comment.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002/adrv9002_remote_c_mode_sel.png" width="600" hspace="40"/><br>

- Compile the C source code (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc adrv9002-iiostream.c -o adrv9002-iiostream -liio

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_c_terminal_compile.png" width="600" hspace="40"/><br>

- Run the C executable (use your relevant target IP address here)

        $ ./adrv9002-iiostream ip:192.168.0.2

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_c_terminal_output.png" width="600" hspace="40"/><br>

### Software for the MATLAB demonstration

_**NOTE**: This example is demonstrated with an internal loopback configuration enabled on both TX channels in ADRV9002._

**This demonstration requires a licensed version of MATLAB and Simulink along with the Communication Toolbox installed.**

There are a few software components that need to be installed in order to run this demonstration successfully:

#### Install MATLAB

- Follow [these](https://in.mathworks.com/help/install/ug/install-products-with-internet-connection.html) instructions to install MATLAB and Simulink
- Use Add-On Manager to install [Communication Toolbox](https://www.mathworks.com/products/communications.html) in MATLAB

#### Install LibIIO - API library for IIO

- Download and run the LibIIO installer from the GitHub releases page [here](https://github.com/analogdevicesinc/libiio/releases/tag/v0.21)

### Run MATLAB
- Download the MATLAB source for [DDS Single Tone](https://github.com/ArrowElectronics/libiio-matlab/tree/2021_R1/examples/adrv9002_dds_singletone) demo from the github repository. Demo examples for [DAC/DMA Buffer](https://github.com/ArrowElectronics/libiio-matlab/tree/2021_R1/examples/adrv9002_dma) and [DDS Dual Tone](https://github.com/ArrowElectronics/libiio-matlab/tree/2021_R1/examples/adrv9002_dds_dualtone) signals are also available on the respective links as per desired application.

- Open the Simulink model DAQ9002.slx file

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_matlab_simulink_block.png" width="600" hspace="40"/><br>

- Double click on the system object block of adrv9002-phy. Set your relevant target IP Address in the "IP Address".

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_matlab_system_object_1.png" width="600" hspace="40"/><br>

- Double click on the system object block of axi-adrv9002-tx-lpc. Set your relevant target IP Address in the "IP Address".

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_matlab_system_object_2.png" width="600" hspace="40"/><br>

- Set your preferred stop time or keep it at default (inf) and run the simulation to see waveforms

The following capture shows a DDS single tone waveform on both channels. Channel 1 has I and Q components at a 5kHz frequency at a 0.9 scale value while Channel 2 has 10kHz frequency at a 0.5 scale value.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_matlab_timescope.png" width="600" hspace="40"/><br>

The following capture shows the FFT output of the I channel of Channel 1 at 5kHz frequency from the Spectrum Analyser.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9002_remote_matlab_fft_channel1.png" width="600" hspace="40"/><br>

**NOTE**: Output shown here is of only the DDS generated single tone waveforms. Examples for DMA/DAC Buffer and DDS Dual Tone signals have also been provided that can be utilized based on the desired application.

### Shutting down the demo

* Power down the target. Type the following at the terminal prompt  
  
        $ poweroff  

* Wait until the linux terminal shows

        $ reboot : System Halted

* Close out IIO Oscilloscope and all associated windows  

***

__[Prev- Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(ADRV9002))__

__Next Steps -__\
   &nbsp; &nbsp; &nbsp; __[Explore the ADRV9002 Platform Architecture](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Architecture)__\
   &nbsp; &nbsp; &nbsp; __[Build the ADRV9002 Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-the-Example-Design)__

__[Return to Quick Start Guide Table of Contents](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Quick-Start-Guide)__\
__[Return to ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-User-Guide)__\
__[Return to Arrow High-Speed Converter Platforms Home](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#platforms)__

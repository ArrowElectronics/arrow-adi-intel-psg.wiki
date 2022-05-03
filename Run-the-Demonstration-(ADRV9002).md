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

### Connect to the target

* Select the __Remote Devices__ option and enter the IP address __192.168.0.2__ and click the ___Refresh___ button..
* A successful connection results in discovery of the IIO devices. Press __OK__ to continue.  
_(Note that ***Refresh*** may have to be clicked more than once if the connection is not successful)_

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/settings_adrv9009.png" width="400" hspace="40"/>

### Load a demonstration profile

The AD9009 is a highly programmable device. The local oscillator, low noise amplifier gain and bandwidth are among some of the available parameters that can be preset. A predefined profile is recommended for the demo.

* Load the indicated profile

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/profile_adrv9009.png" width="400" hspace="40"/><br>

* Clear the error message. Press Close.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/load_failed_adrv9009.png" width="200" hspace="40"/><br>

* Set the _Receiver Gain Control_ to ___slow_attack___ mode

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/rcvr_gain_control_adrv9009.png" width="400" hspace="40"/>

### Tune the Arria&reg; 10 SoC Transceivers

Ther Arria 10 gigabit transceivers require tuning to match the bandwidth of the chosen IIO Oscilloscope profile. Critical Link developed a Linux application (gxb-tuner) to implement this function.

* Open the Putty terminal and select SSH. Set the IP address to 192.168.0.2 and press open.
* Login in remotely to the target using root, analog as the username and password.
* Run gxb-tuner with the selected ini profile

      $ gxb-tuner -n -c config_rx200bw_obs400bw.ini

### Transmit DDS Waveforms

The IIO Oscilloscope includes _Transmit_ / _Direct Digital Synthesis_ (DDS) waveform controls. Users specify, through the GUI, a selection of waveforms to be transmitted. Simpler waveforms are created and sent from the AD9009 device, while more complex waveforms are sent via the JESD interface from the FPGA to the AD9009.

## Transmit a One CW tone

* Select the __One CW Tone__ option in the _DDS mode_ pulldown menu
* Select an appropriate frequency in MHz. __5-20 MHz__ is suitable for the demo profile.
* Select a _Scale_ of **-12 dB** (default)
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone_adrv9009.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage0_q__
* In the _Plot Type_ section select the __Time Domain__ mode and __64 Samples__
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot capture__ to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone_capture_adrv9009.png" width="600" hspace="40"/><br>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __4096 FFT Size__ and set Average to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__  
_(Note that your peak marker values may differ from those shown in the image. The LO is set to 2335 MHz in this configuration)_

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone_fft_capture_adrv9009.png" width="600" hspace="40"/>

## Transmit Two CW tones

* Select the __Two CW Tones__ option in the _DDS mode_ pulldown menu
* Select appropriate frequencies in MHz. __5__ and __10 MHz__ are suitable choices.
* Select a Scale of **-12 dB** (default)
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones_adrv9009.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage_q__
* In the _Plot Type_ section select the __Time Domain__ mode and __64 Samples__
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot__ capture to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones_capture_adrv9009.png" width="600"  hspace="40"/>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __4096 FFT Size__ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones_fft_capture_adrv9009.png" width="600" hspace="40"/>

## Transmit Complex waveforms

* Select the __DAC Buffer Output__ option in the _DDS mode_ pulldown menu
* Select __qam16_20M__ waveform
* Select DAC Channels __voltage0__ and __voltage1__

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dac_buffer_output_adrv9009.png" width="400" hspace="40"/>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __4096 FFT Size__ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/qam16_20M_fft_capture_adrv9009.png" width="600" hspace="40"/>

Change the file selection to __LTE20__

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/lte20_fft_capture_adrv9009.png" width="600" hspace="40"/>

Change the file selection to __Tx_20MHz_245.76Msps_PeakScaling3.0dBFS_ETM1.1_PAR7.5db_Offset0MHz_4Carrier__

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/4carrier_fft_capture_adrv9009.png" width="600"  hspace="40"/>

### Shutting down the demo

* Connect the USB cable provided in the box to the __CONSOLE__ port of the baseboard (marked as such with silkscreen)
* Launch a linux terminal (like _Tera Term VT_ or _Putty_) and connect using __serial port__
* Select __115200__ baud
* Power down the target. At the linux prompt, type  
  
        $ poweroff  

* Wait until the linux terminal shows

        $ reboot : System Halted

* Turn power off to the MitySOM&reg;-A10S dev kit with the power slider switch 
* Close out IIO Oscilloscope and all associated windows
* Switch to the DHCP server command window and hit any key to terminate (it takes 2 times)

___Important: DO NOT just click 'X' on the DHCP server command window to close it as it will not properly end the script and restore proper settings to the PC___

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/terminal_terminate_x.png" width="500"  hspace="40"/><br>  
  
---

__[Prev- Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(ADRV9002))__

__Next Steps -__\
   &nbsp; &nbsp; &nbsp; __[Explore the ADRV9002 Platform Architecture](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Architecture)__\
   &nbsp; &nbsp; &nbsp; __[Build the ADRV9002 Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Build-the-Example-Design)__

__[Return to Quick Start Guide Table of Contents](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-Quick-Start-Guide)__\
__[Return to ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9002-Platform-User-Guide)__\
__[Return to Arrow High-Speed Converter Platforms Home](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#platforms)__

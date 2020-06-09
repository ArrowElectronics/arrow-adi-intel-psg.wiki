## Run the Demonstration

### Define the host PC IP address

A wired point to point connection between the host PC and the embedded target is required. Use the DHCP server utility to setup the host and target IP addresses. The target should be powered up for at least 30 seconds before the DHCP server utility is launched.

* Find the ___dhcp_server___ folder which contains the DHCP Server,
* Right-click the ___JESD204B\_Demo.bat___ file and select "Run As Administrator" and agree to it,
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

* Select the Remote Devices option and enter the IP address 192.168.0.2 and click the ___Refresh___ button..
* A successful connection results in discovery of the IIO devices. Press OK to continue. 

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/settings.png" width="400" hspace="40"/>

### Load a demonstration profile

The AD9375 is a highly programmable device. The local oscillator, low noise amplifier gain and bandwidth are among some of the available parameters that can be preset. A predefined profile is recommended for the demo.

* Load the indicated profile

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/profile.png" width="400" hspace="40"/><br>

* Set the Receiver Gain Control to Automatic mode

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/rcvr_gain_control.png" width="400" hspace="40"/>


### Transmit DDS Waveforms

The IIO Oscilloscope includes Transmit / Direct Digital Synthesis (DDS) waveform controls. Users specify, through the GUI, a selection of waveforms to be transmitted. Simpler waveforms are created and sent from the AD9375 device, while more complex waveforms are sent via the JESD interface from the FPGA to the AD9375.

## Transmit a One CW tone

* Select the One CW Tone option in the DDS mode pulldown menu
* Select an appropriate frequency in MHz. 5-20 MHz is suitable for the demo profile.
* Select a Scale of -12 dB (default)
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage0_q__
* In the _Plot Type_ section select the __Time Domain__ mode and __64__ Samples
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot__ capture to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone_capture.png" width="600" hspace="40"/><br>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __4096__ _FFT Size_ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/one_cw_tone_fft_capture.png" width="600" hspace="40"/>

## Transmit Two CW tones

* Select the Two CW Tones option in the DDS mode pulldown menu
* Select appropriate frequencies in MHz. 5 and 10 MHz are suitable oices.
* Select a Scale of -12 dB (default)
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the Plot window. Add a Plot window if necessary. File --> New Plot
* In the Plot Channels section select voltage0_i and voltage_q
* In the Plot Type section select the Time Domain mode and 64 Samples
* Press the Capture / Stop button for a continuous waveform. Press the Single Shot capture to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones_capture.png" width="600"  hspace="40"/>

View the wave in the frequency domain:

* In the Plot Type section select the Frequency Domain mode.
* Select a 4096 FFT Size and set Average to 10.
* Press the Capture / Stop button for a continuous display of the spectrum.
* Right click in the display plot and select Peak Markers
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/two_cw_tones_fft_capture.png" width="600" hspace="40"/>

## Transmit Complex waveforms

* Select the DAC Buffer Output option in the DDS mode pulldown menu
* Select qam16_20M waveform
* Select DAC Channels voltage0 and voltage1

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/dac_buffer_output.png" width="400" hspace="40"/>

View the wave in the frequency domain:

* In the Plot Type section select the Frequency Domain mode.
* Select a 4096 FFT Size and set Average to 10.
* Press the Capture / Stop button for a continuous display of the spectrum.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/qam16_20M_fft_capture.png" width="400" hspace="40"/>

Change the file selection to LTE20

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/lte20_fft_capture.png" width="400" hspace="40"/>

Change the file selection to Tx_20MHz_245.76Msps_PeakScaling3.0dBFS_ETM1.1_PAR7.5db_Offset0MHz_4Carrier

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/4carrier_fft_capture.png" width="400"  hspace="40"/>


### Create Plots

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

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/terminal_terminate_x.png" width="500"  hspace="40"/>

<br><br>

__[Prev- Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(ADRV9375))__

__Next Steps -__\
   &nbsp; &nbsp; &nbsp; __[Explore the ADRV9375 Platform Architecture](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Architecture)__\
   &nbsp; &nbsp; &nbsp; __[Build the ADRV9375 Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Build-the-Example-Design)__


__[Return to Quick Start Guide Table of Contents](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Quick-Start-Guide)__\
__[Next- ADRV9375 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-User-Guide)__\
__[Next- Arrow High-Speed Converter Platforms Home](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki#platforms)__



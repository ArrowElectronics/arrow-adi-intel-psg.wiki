
## Introduction

The ADRV9009 has many filters in its transmit and receive paths (seen in the ADRV9009 block diagram below).

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/adrv9009_full_bd.png" width="750" />

The ADRV9009 Filter Design Wizard can be used to design programmable FIR filters based on custom sampling rate, bandwidth, and weighting parameters which affect passband ripple and stopband attenuation, save the input parameters and FIR coefficients to a file which can be loaded into the ADRV9009 .

The AD9528 Clock settings are also selected by the user.

Filter response can be viewed at the time of generation.

It is available as source code to be compiled into MATLAB, or stand-alone executable which needs the MATLAB Runtime Engine to be installed.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADRV9009_Filter_Design_Wizard.png" width="800"/>

### Installing the MATLAB Runtime Engine ###

- Copy the [MATLAB Runtime Engine](https://www.mathworks.com/products/compiler/matlab-runtime.html) executable. It must be version R2015b (9.0).
- Run the downloaded .exe file and follow installation procedure

### ADRV9009 Filter Wizard ###

There are a few steps to acquiring the Filter Wizard and installing it.

  1. Download the [ADRV9009 Filter Wizard](http://www.analog.com/media/en/evaluation-boards-kits/evaluation-software/ADRV9008-x-ADRV9009-profile-config-tool-filter-wizard-v2.4.zip) ZIP file
  2. Unzip it in a folder of your choice
  3. Execute the .exe file


### Using the Filter Wizard ###

Please read through the short text on the **Instruction** tab of the Wizard before using the it. Note also the links at the bottom of the **Instructions** tab, one of which takes you back to the ADI Wiki page and the other takes you to the ADI Engineer Zone forum. Any questions about the Wizard will be addressed in this forum.

The Instructions page is one of several tabs in the GUI. The other tabs are used to display filter responses for each channel type after clicking on “Generate Profiles” as described below.

It's important to understand that while the AD9371 has separate transmitter, receiver, observation receiver, and sniffer receiver signal paths, all of their digital filters and data converters receive their clocks from a common clocking system, referred to as the Clock PLL (and dividers). Even though the input fields show user configurable sampling rates for each of the different sections, there are rules that must be followed in order to generate a configuration that the AD9371 can use.

The complete set of rules used by the GUI is also listed further down this Wiki page.

1. The Tx Input Sample Rate must be the same as the ORx Output Sample Rate as internal and external AD9371 calibrations require these rates to be the same
2. The ORx Output Sample Rate must be a power of 2 multiple of the Rx Output Rate to satisfy JESD204B requirements
3. The Tx Synthesis (total) bandwidth must be less than 82% of the Tx sample rate
4. The ORx RF BW must be greater than 33% and less than 82% of the ORx sample rate
5. The Rx RF BW must be greater than 33% and less than 82% of the Rx sample rate

The “Tx Input Sample Rate” is the data rate of the “I” and “Q” samples. This is the data rate output from the baseband processor to the ADRV9009 . These samples are serialized and sent across the JESD204B interface. Once deserialized by the AD9371, the data rate input to the filtering blocks in the AD9371 is this same “Tx Input Sample Rate”.

**Tx Profile** Section Tx Total RF BW and the Tx Primary Signal BW. The Tx Total RF BW in MHz is the total bandwidth used primarily by PA linerization algorithms such as digital predistortion. It is also referred to in user guides and the Wizard error messages as the “synthesis” bandwidth. It is expected that signals outside of the “Primary Signal BW” but inside the “Total RF BW” will be lower in level than the primary signals levels. As an example, a desired signal may occupy 18 MHz of bandwidth and an FPGA predistortion algorithm may linearize five times beyond that signal to reduce undesired emissions. The primary BW would then be 18 MHz and the total BW would be 90 MHz.

The “Pass Band Weight” and “Stop Band Weight” are configurable. These values are used to create a ratio. If the ratio is “1”, then equal weighting is given to achieving low passband ripple and high stopband attenuation. The Wizard will use all FIR taps it has available to achieve this. Typical ripple values are less than 0.5 dB and typical attenuation values are greater than 50 dB. A specific configuration may make it difficult to generate a FIR filter with both expected ripple and attenuation performance. It may also be desirable to have better attenuation than the program generates by default. Changing the ratio of weights alters the emphasis the Wizard places on meeting its objectives. For example, changing the ratio by setting the Stop Band Weight to “100” will sacrifice some passband ripple but improve the stop band attenuation. It is difficult to quantify a ratio that always results in the same amount of emphasis and de-emphasis. If the Wizard can easily achieve good ripple and attenuation as mentioned above, then a ratio of 10:1 can make a significant difference in the results. If the change in filter performance is not large enough, increase the ratio. The values are real numbers so setting the weights to 1:10 (passband to stopband) is the same as setting them to 0.1:1.

Next is the **ORx Profile** section. The ORx signal path input is intended to be used with PA linearization algorithms as mentioned above. While the main receive path (see below) is intended just for the desired signal, the ORx path was designed for use with PA linearization algorithms. It can support a wider bandwidth than the main Rx path because it is feeding back the desired signal plus the spectral regrowth to the baseband processor. The spectral regrowth is usually at least 2 times and occasionally as much as five times the bandwidth of the desired signal received by the main receive path.

The sample rate is the output data rate sent to the JESD204B serializer.

The RF BW is the complex bandwidth used by the ORx signal path.

Weighting is described in the Tx section.

The **Rx Profile** section is next. Sample rate, bandwidth, and weighting are described in previous sections.

The **SnRx Profile** section allows for configuration of the sniffer receiver signal path. The maximum bandwidth of this path is 20 MHz and the maximum sampling rate is 30.72 MSPS. Otherwise, the user-configurable fields are as described in previous sections.

The defaults populated at startup will generate valid FIR filters if the user merely presses the “Generate Profiles” button. The window to the right will show the resulting composite response for the entire signal path as well as responses for the various blocks within the chip.

When you click on the “Output Profile to Files” button, the wizard generates four files as described below:

1. <file_name>.txt - Used for configuring AD9371 in GUI and script generation
2. <file_name>_AD9528.txt – Used for configuring AD9528 using TES GUI only, it will be generated if box is checked against “Write AD9528 settings to File” option.
3. <file_name>_orxadc.txt – Used by GUI for plotting ORX ADC STF response only
4. <file_name>_rxadc.txt - Used by GUI for plotting RX ADC STF response only

### AD9371 Filter Wizard Rules ###

The wizard does limit/error checking when data is entered.  It indicates this with red text at the bottom of the Wizard as well as a pop up window. The rules are listed below:

- Tx Rules
   - 30 MSPS < = Tx Input Sample Rate < = 320 MSPS
   - 10 MHz < = Tx Primary Signal BW < = 100 MHz
   - 20 MHz < = Tx RF (Synthesis) BW < = 240 MHz
   - Tx Primary Signal BW < = Tx RF (Synthesis) BW
   - Tx Primary Signal BW < 0.33 * Tx Input Sample Rate
   - Tx Synthesis BW < 0.82 * Tx Input Sample Rate
   - 370 MHz < = DAC Clock Rate ⇐ 640 MHz
   - Tx FIR number of coefficient options: 16, 32, 48, 64, 80 (max number may be less than 80 due for high sample rates)
   - Tx Input Sample Rate = ORx Output Sample Rate
   - Tx FIR decimation options: 1, 2, 4 (NOTE: 4 not currently supported by Wizard; to be added in future release)
- Rx Rules
   - 20 MSPS < = Rx Output Sample Rate < = 200 MSPS
   - 8 MHz < = Rx Signal BW < = 100 MHz
   - Rx Signal BW > = 0.4 * Rx Output Sample Rate
   - Rx Signal BW < = 0.82 * Rx Output Sample Rate
   - 800 MHz < = ADC Clock Rate < = 1600 MHz when using the “decimate-by-five” stage after the ADC
   - 800 MHz < = ADC Clock Rate < = 1280 MHz when using the “decimate-by-four” stages after the ADC (currently not supported)
   - Rx ADC clock rate must equal the ORx ADC clock rate which implies that the Rx and ORx sampling rates must be related by a power of 2 at a minimum and, depending on the filters which can be enabled and bypassed, possibly even more tightly contrained
   - Rx FIR number of coefficients: 24, 48, 72 (maximum may be less than 72 for higher sampling rates)
   - Rx FIR decimation options: 1, 2, 4
- ORx Rules
   - 8 MHz < = ORx Signal BW < = 240 MHz
   - 20 MSPS < = ORx Output Sample Rate < = 320 MSPS
   - ORx Signal BW > = 0.4 * ORx Output Sample Rate
   - ORx Signal BW < = 0.82 * ORx Output Sample Rate
   - 800 MHz < = ADC Clock Rate < = 1600 MHz when using the “decimate-by-five” stage after the ADC
   - 800 MHz < = ADC Clock Rate < = 1280 MHz when using the “decimate-by-four” stages after the ADC (currently not supported)
   - ORx FIR number of coefficients: 24, 48, 72 (maximum may be less than 72 for higher sampling rates)
   - ORx FIR decimation options: 1, 2, 4
   - Tx Input Sample Rate = ORx Output Sample Rate


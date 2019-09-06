# Under Construction #

## Introduction

The AD9371 has many filters in its transmit and receive paths (seen in the AD9371 block diagram below).

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ad9371_full_bd.PNG" width="750" />

The AD9371 Filter Design Wizard can be used to design programmable FIR filters based on custom sampling rate, bandwidth, and weighting parameters which affect passband ripple and stopband attenuation, save the input parameters and FIR coefficients to a file which can be loaded into the AD9371.

The AD9528 Clock settings are also selected by the user.

Filter response can be viewed at the time of generation.

It is available as source code to be compiled into MATLAB, or stand-alone executable which needs the MATLAB Runtime Engine to be installed.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/AD9371%20Filter%20Design%20Wizard.jpg" width="750"/>

### Installing the MATLAB Runtime Engine ###

- Copy the [MATLAB Runtime Engine](https://www.mathworks.com/products/compiler/matlab-runtime.html) executable. It must be verion R2015b (9.0).
- Run the downloaded .exe file and follow installation procedure
- Download the AD9371 Filter Wizard and install it following the instructions below:
  1. Download the [AD9371 Filter Wizard](ftp://adirfbwacust:67f1BoY@ftp.analog.com/AD9371_Filter_Wizard/AD9371FilterWizard_EXE_v1.10.zip)
  2. Click the Green "Clone or Download" button and select "Download ZIP"
  3. 



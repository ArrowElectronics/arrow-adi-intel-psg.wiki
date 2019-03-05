# I/Q Correction  

As shown in the previous section, in an _FMComms_ system, the complex modulation/demodulation scheme is used. In theory, the two baseband signals (_in-phase_ and _quadrature_) should be orthogonal to each other with the same amplitude. However, due to the different channel environments and component properties *(This
imbalance mainly attributes to the mismatched components in
the in-phase (I) and the quadrature (Q) branches. Examples include
but not limited to an imperfectly balanced local oscillator
(LO) and/or baseband low pass filters (LPF) with mismatched
frequency responses.)* , there is usually offset on the phase and the amplitude, which sets the context of _I/Q correction_. 





## Why I/Q Correction  

The _I/Q imbalance_ is commonly seen in any _RF_ front-end that exploits analog quadrature down-mixing. 
With an imbalanced I/Q, there will be several problems.

In contrast to an ideal down-converter that performs simple frequency shifting, a down-converter with I/Q imbalance not only down-converts the desired signal, but also introduces its image interference. Such image interference, if left uncorrected, presents an error floor which limits the demodulation performance. 
Moreover, although the I/Q imbalance introduced by the _LO_ may be assumed constant over the signal bandwidth, the mismatches in the subsequent baseband I/Q amplifiers and filters tend to vary with frequencies. Such
frequency-dependent I/Q imbalance is particularly severe in a _wideband direct-conversion receiver_ and the corresponding estimation and compensation process becomes more challenging. _(Guanbin Xing, Manyuan Shen, and Hui Liu. Frequency Offset and I/Q Imbalance Compensation for Direct-Conversion Receivers. IEEE TRANSACTIONS ON WIRELESS COMMUNICATIONS, VOL. 4, NO. 2, MARCH 2005.)_ 

In order to overcome these problems and to realize a successful communication, it is necessary to implement the I/Q correction in the _FMComms_ system.


## Math of I/Q Correction  

We will use the algorithm introduced in _[S.W. Ellingson's paper](http://www.ece.vt.edu/swe/argus/iqbal.pdf)_  ___Correcting I-Q Imbalance in Direct Conversion Receivers___  to conduct the I/Q correction.

Given a single tone that converts the signal from _RF_ to _baseband_, ideally, the two baseband signals (_in-phase_ and _quadrature_) should be orthogonal to each other with the same amplitude. Without loss of generality, we normalize the magnitude and the phase, then the two signals can be expressed as: 

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/icoswt.png" hspace="50" />  
  
and  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/qsinwt.png" hspace="50" />,  


where ___omega___  is the baseband frequency of the tone.

However, due to the different channel environments and component properties, there is usually _DC bias_, as well as the offset on the phase and the amplitude, which makes the two signals as following:  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/iprime_acoswt.png" hspace="50" />  
  
and  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/qprime_sinwt.png" hspace="50" />  
  


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/beta_description.PNG" width="950" />  
  

Since the DC biases can be easily found out by calculating the mean value of the signals, the main challenge is to correct the following two signals:

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_prime_prime_acoswt.png" hspace="50" />,  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/q_prime_prime_sin_wt_plus_psi.png" hspace="50" />,  
  
  

and recover them back to ___I(t)___ and ___Q(t)___. Using _Trigonometric Identities_, these two equations can be rewritten in the matrix format:  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/matrix_2x1_iprimeprime.png" hspace="50" />  
  
Then according to the _linear algebra_, ___I(t)___ and ___Q(t)___ can be obtained by doing a _matrix inverse_:  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/matrix_2x1_iq.png" hspace="50" />  
  
  
<br><br>
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_q_matrix_block.PNG" width="800" />  
 
  
Please refer to the [_S.W. Ellingson's paper_](http://www.ece.vt.edu/swe/argus/iqbal.pdf|]) for the detailed procedures of finding out the correction matrix parameters. 



## Implementation  

Based on the theory introduced in the previous section, the implementation of _I/Q correction_ is conducted in two steps, namely the ___correction matrix calculation___ and the ___matrix multiplication___. Specifically, in the first step, we use some software, such as _MATLAB&trade;_ or _Simulink&trade;_, to calculate the parameters of the correction matrix. Then in the second step, we use hardware to implement the matrix multiplication and obtain the corrected _I_ and _Q_.  

### Simulink&trade; Model  

A _Simulink&trade;_ model is created to calculate the parameters of the correction matrix. The top level of the model is shown in the figure below:  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/model_top.jpg" width="800" />  
  
In this model, the _amplitude_, _phase_ and _DC offset_ of the _I_ and _Q_ signals are specified by the users. These two signals are ***I'(t)*** ***Q' (t)*** in the previous section, which serve as the input to the _IQ correct subsystem_. In real-world application, these two inputs can be captured data from users' systems. For example, the output data from ADC on the receiver side. 
The output of the _IQ correct subsystem_ are the parameters of the correction matrix (_A_, _C_, _D_). The structure of this subsystem is shown below:  
 
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/subsystem.jpg" width="900" />  
  


Basically, this subsystem executes Step 2 through Step 7 of the algorithm in S.W. Ellingson's paper. In order to facilitate the real-world application, this model supports fixed point data type and sample-based processing. It is noted that all the averaging operations are implemented by FIR filter.  

You can download the _Simulink&trade;_ model from below:  
- [iqcorrection.zip](https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/iqcorrection.zip)  
  
Pay attention to the output data type of each block. It should be defined according to the range of the data value of your system. Otherwise, you will not get the correct result.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/matlab_info.PNG" width="800" />  

### HDL  

The _HDL_ is implemented for matrix multiplication on _FPGA_. It takes the correction matrix parameters as input, and multiplies them with the observed _I_ and _Q_ signals to get the corrected signals.


### Results  

In this section, the _time-domain_ and _scatter_ plots of _I_ and _Q_ signals from the _Simulink&trade;_ model are shown before and after _I/Q correction_. Comparing the figures, it is easy to find the impact of _I/Q correction_.   


### Without I/Q Correction  

Before the I/Q correction, it is obvious that the amplitude of the _I_ and _Q_ signals is very different, and their phase difference is not 90 degrees. The scatter plot shows an ellipse, which also reflects the imbalance of _I_ and _Q_.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/before.png" width="800" hspace="50" />  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/scatter1.png" hspace="70" />  
  
  
### With I/Q Correction  

After the _I/Q correction_, the amplitude of the _I_ and _Q_ signals is identical, and they are orthogonal to each other. Therefore, the scatter plot shows a perfect circle centering in the origin.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/after.png" width="800" hspace="50" />  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/scatter2.png" hspace="70" />  
  
<br><br>  

<a href="https://ez.analog.com/community/fpga"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/support.PNG" width="800" /></a>


<br><br>  

__[Return to IQ Rotation and Correction](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/IQ-Rotation-and-Correction)__  

<br>  

<!-- 
<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
-->
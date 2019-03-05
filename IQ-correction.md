#### coming soon  
<!-- 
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

<m> I prime prime(t)=alpha cos(omega t) </m>,

<m> Q prime prime(t)=sin(omega t + psi) </m>,

and recover them back to <m>I(t)</m> and <m>Q(t)</m>. Using Trigonometric Identities, these two equations can be rewritten in the matrix format: 

<m> [matrix{2}{1}{{I prime prime(t)} {Q prime prime(t)}}] =[matrix{2}{2}{alpha 0 {sin(psi)} {cos(psi)}}] [matrix{2}{1}{{I(t)} {Q(t)}}] </m>.

Then according to the linear algebra, <m>I(t)</m> and <m>Q(t)</m> can be obtained by doing a matrix inverse: 

<m> [matrix{2}{1}{{I(t)} {Q(t)}}] =[matrix{2}{2}{alpha^{-1} 0 {-alpha^{-1}tan(psi)} {sec(psi)}}] [matrix{2}{1}{{I prime prime(t)} {Q prime prime(t)}}] </m>.

<WRAP info><m> [matrix{2}{1}{{I(t)} {Q(t)}}] =[matrix{2}{2}{A 0 C D}] [matrix{2}{1}{{I prime prime(t)} {Q prime prime(t)}}]=[matrix{2}{2}{A 0 C D}] [matrix{2}{1}{{I prime(t)-beta_I} {Q prime(t)-beta_Q}}] </m>, 

where <m>I prime(t)</m> and <m>Q prime(t)</m> are observed signals, and <m>A, C, D</m> are correction matrix parameters.</WRAP>

Please refer to the S.W. Ellingson's paper(([[http://www.ece.vt.edu/swe/argus/iqbal.pdf|S.W. Ellingson's paper]])) for the detailed procedures of finding out the correction matrix parameters. 



===== Implementation =====
Based on the theory introduced in the previous section, the implementation of I/Q correction is conducted in two steps, namely the correction matrix calculation and the matrix multiplication. Specifically, in the first step, we use some software, such as MATLAB or Simulink, to calculate the parameters of the correction matrix. Then in the second step, we use hardware to implement the matrix multiplication and obtain the corrected I and Q.  

==== Simulink Model ====
A Simulink model is created to calculate the parameters of the correction matrix. The top level of the model is shown in the figure below:

{{model_top.jpg?600|Model diagram}}

In this model, the amplitude, phase and DC offset of the I and Q signals are specified by the users. These two signals are <m>I prime(t)</m> and <m>Q prime(t)</m> in the previous section, which serve as the input to the IQcorrect subsystem. In real-world application, these two inputs can be captured data from users' systems. For example, the output data from ADC on the receiver side. 
The output of the IQcorrect subsystem are the parameters of the correction matrix (A, C, D). The structure of this subsystem is shown below:  

{{subsystem.jpg?900|Subsystem diagram}}

Basically, this subsystem executes Step 2 through Step 7 of the algorithm in S.W. Ellingson's paper. In order to facilitate the real-world application, this model supports fixed point data type and sample-based processing. It is noted that all the averaging operations are implemented by FIR filter.

<WRAP round download 80%>
You can download the Simulink model from below:
  * {{iqcorrection.zip}}  

Pay attention to the output data type of each block. It should be defined according to the range of the data value of your system. Otherwise, you will not get the correct result.
</WRAP>

<WRAP round info 80%>
In order to run this model, your MATLAB license needs to include the following components:
  * MATLAB      
  * Simulink       
  * Communications System Toolbox                
  * DSP System Toolbox        
  * Fixed-Point Designer

If you want to generate HDL code from this model, the following component is also required:     
  * HDL Coder                                                     
</WRAP>
==== HDL ====
The HDL is implemented for matrix multiplication on FPGA. It takes the correction matrix parameters as input, and multiplies them with the observed I and Q signals to get the corrected signals.


===== Results =====
In this section, the time-domain and scatter plots of I and Q signals from the Simulink model are shown before and after I/Q correction. Comparing the figures, it is easy to find the impact of I/Q correction.   


==== Without I/Q Correction ====
Before the I/Q correction, it is obvious that the amplitude of the I and Q signals is very different, and their phase difference is not 90 degrees. The scatter plot shows an ellipse, which also reflects the imbalance of I and Q.

{{before.png?800|Block diagram}}
{{scatter1.png}}
==== With I/Q Correction ====
After the I/Q correction, the amplitude of the I and Q signals is identical, and they are orthogonal to each other. Therefore, the scatter plot shows a perfect circle centering in the origin.

{{after.png?800|Block diagram}}
{{scatter2.png}}

<WRAP round help 80%>
  * Questions? [[https://ez.analog.com/community/fpga|Ask Help & Support]].
</WRAP>

-->
<br><br>  

__[Return to IQ Rotation and Correction](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/IQ-Rotation-and-Correction)__  

<br>  

<!-- 
<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
-->
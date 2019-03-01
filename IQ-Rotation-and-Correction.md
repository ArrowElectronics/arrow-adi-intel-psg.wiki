# I/Q Rotation  
 
In many multi-channel RF systems like the _AD-FMCOMMS5&trade;_, or even on the _AD-FMCOMMS2&trade;_ or _AD-FMCOMMS3&trade;_,  it is necessary to measure or correct for the phase difference between two complex (_I/Q_) RF signals. 

From a pure mathematical description, a single sine wave has no phase, a phase can only develop between two different sine waves. The added complexity is that we do not have a single real signal (_sine wave_), we have a complex signal:  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/complex_signal.png" />  
  
  
Rotating this signal by 180° or <m>pi</m> radians, becomes  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/complex_signal_rotate_90.png" />  
  
and this is the result we want to be able to find, and eventually correct for.  
(If you are not sure why the math works this way, check out this [explanation](http://whiteboard.ping.se/SDR/IQ)).

[_I/Q correction_](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/IQ-correction) - is phase shifting _Q_ with respect to a fixed _I_, and making the magnitudes of _I_ and _Q_ equal. In the [_AD9361&trade;_](http://www.analog.com/AD9361)/[_AD9364&trade;_](http://www.analog.com/AD9364) this is done inside the device automatically, and is know as _Quadrature correction_.

The first stage we will examine is measuring phase differences.

### Determining Phase difference  

In the classical sense - when measuring phase synchronization of different signals, only the phase is important. No restriction on the amplitudes is imposed. Thus, the phase synchronization of coupled systems is defined as the appearance of relations between their phases, while the amplitudes can remain non-correlated. Many of the techniques below will measure _phase_/_frequency_/_amplitude_ differences, and others will simply measure _phase_ only. Depending on the application, and signal, different schemes may provide better results.

Although _Simulink&trade;_ may have a block to directly measure [phase difference between two complex input signals](http://www.mathworks.com/help/comm/ref/complexphasedifference.html), most other environments do not, and we will need to get a better understanding how to do this.

The exact method of measuring a phase difference between two RF signals depends on the signal, and application  in question:
  * Is there noise in the signals, is the noise correlated, or is it random Gaussian noise in both?
  * What does the signal look like?  
     * Is it a wide-band signal (like _QPSK_, _QAM_, _LTE_, etc), or is it a single-tone, constant-frequency signal?  
     * Is the frequency of the signal changing (like a chirp?)
  * Is the amplitude of the two signals close to being the same? or are they very different?
  * Does the application need the average phase lag across the entire _frame_/_dataset_, or does it require tracking of how the phase changes throughout time?

Depending on your answer to these questions, you could consider the following techniques:
  * _zero crossings_ - while this can be done with the I/Q separately, it's computationally intensive to look at 2 different I, and 2 different Q signals, and then average/combine the difference. This also has issues if there are small amounts of _DC offset_, or amplitude differences between the signals . The other options below do not have these same drawbacks.
  * [Cross Correlation](https://en.wikipedia.org/wiki/Cross-correlation) : This is implemented in the [iio oscilloscope]( https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope) application, by using the code found in [David E. Narváez](http://blog.dmaggot.org/about/) post about his [thesis project](http://blog.dmaggot.org/2010/06/cross-correlation-using-fftw3/), and in his [Github repository](https://github.com/dMaggot/libxcorr).  This measures similarity (_phase_ and _magnitude_) of two series (in this case either _real_ or _complex_ signals) as a function of the lag of one relative to the other.  The downside of this is its accuracy is based on the sample time relative to the signal being analyzed.  In this case, both amplitude and phase/frequency are examined.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Inner-product-angle.png" width="150" vspace="20" hspace="70" />  
  
  * _single point analysis_ : this uses the above picture, and looks at the phase between 2 points. Since we are not really interested in a point in time (since this isn't how complex modulation works), this isn't applicable, or implemented. The below methods treat things with multiple captured samples, and are used, but are mostly based on this [_Law of cosines_](https://en.wikipedia.org/wiki/Law_of_cosines) developed by [_Euclid of Alexandria_](https://en.wikipedia.org/wiki/Euclid) in the 3rd century BC). The only issue is that the _law of cosines_, always provides the _inside_, or _obtuse angle_, not the _reflex_ one, which may be the one we are interested in.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/angle-obtuse-vs-reflexive.gif" width="150" hspace="70" vspace="20" />    
  

  * [Inner Product](https://en.wikipedia.org/wiki/Inner_product_space) - although this works better for _pure sinusoids_, it can be used for arbitrary signals, but what you get is the angle between the two vectors (including all the noise), independent of amplitude. This uses the _single point analysis_ described above, and uses it across the entire sampled data  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/theta_complex_conjugate.png" hspace="70" />    

where  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/overline.png" hspace="70" />  
      
denotes the [_complex conjugate_](https://en.wikipedia.org/wiki/Complex_conjugate)  

  * _Frequency Domain_: This works well for signals which are dominated by a constant frequency. Here you convert your signals into the frequency domain (using _fftw_). Then, find the _bin_ that corresponds to the frequency that you care about and get the angle between the two signals. For example, if we knew that the 18th bin was the frequency of interest, it's just simply :  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/theta_difference.png" hspace="70" />  

You can use the [_Law of cosines_](https://en.wikipedia.org/wiki/Law_of_cosines) to re-write this in the [vector method](https://en.wikipedia.org/wiki/Law_of_cosines#Vector_formulation) (using _dot products_, and therefore [multiplication of the complex conjugate](https://en.wikipedia.org/wiki/Dot_product#Complex_vectors) as:  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/theta_difference2.png" hspace="70" />  
  
When you want to use the _atan_ vs _acos_ depends -- if the angles are close to 90º, use __acos__ (_tan_ of 90º is ∞). The downside is that _cos/acos_ does have symmetry -- there is no way to tell the difference between 45º and -45º, or 90º and -90º so some extra testing of the _real_/_imaginary_ signs may be necessary. If the angles are closer to 0º, use __atan__ (the resolution of _atan_ at 0º is higher than _acos_, so it will provide a more accurate number). Care also must be taken to ensure we are measuring the _reflex angle_ when necessary. This is all implemented in the _iio oscilloscope_ application, just choose 2 complex inputs for the frequency method, and the phase difference at different _bins_ (the markers) will show up.
  * _Hilbert transform_. This can be done, but I have not done it yet, so until I do, you can look it up on [Google](https://google.com)  


### Magnitude  
  
Understanding what sort of issues we are trying to solve -- it's nice to understand the relationship between _phase angle_, and _time lag_/_lead_.  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/psi.png" hspace="70" />  

So for a _1MHz baseband sine wave_, that is off by .5°, that is a   
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/delta.png" hspace="70" />  
  
Like all electromagnetic waves, [_radio waves_](https://en.wikipedia.org/wiki/Radio_wave) travel at the [speed of light](https://en.wikipedia.org/wiki/Speed_of_light) (~0.299792458 meter / ns).  In this case 0.5°, means we could be ~41.64cm off any relative distance measurement (if that is what you are doing).  

This is why we need to be sure we don't think about _baseband_.

For a 1MHz baseband sine wave, that we are modulating to 2.4GHz (_2.401MHz wave_), it's  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/delta2.png" hspace="70" />  
  
This turns into a relative distance measurement of _~0.173 mm_.

Needless to say - we want to be as precise as possible, and make sure we reference things to the _air/RF interface_, not the _baseband signals_.  
  
### Rotating I/Q  

When a single _Continuous Wave_ (_CW_) _RF_ tone is mixed to _baseband_, it creates two signals (_in-phase_ and _quadrature_) that should be orthogonal to each other with the same amplitude. Without loss of generality, we normalize the magnitude and the phase, then the two signals can be expressed as:  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_cos_omega.png" hspace="70" />  

and  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/q_sin_omega.png" hspace="70" />  
  
  
As mentioned above, we want to rotate these signals around the same point, which is the same as providing a constant phase shift.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_prime_cos_omega.png" hspace="70" /> 
 
and  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/q_prime_sin_omega.png" hspace="70" />  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/omega_psi_verbiage.PNG" />  
  

We can use the [trigonometric sum/difference identities](http://www.sosmath.com/trig/Trig5/trig5/trig5.html) to re-write that as:  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_prime_cos_omega2.png" hspace="70" />  

and  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/q_prime_sin_omega2.png" hspace="70" />  
  
and substitute our original uncorrected values, (and swap the order of Q'), so we can see the matrix a little easier...

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_prime_cos_psi.png" hspace="70" /> 
 
and  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/q_prime_sin_psi.png" hspace="70" />  


translating that into a _2 x 4 matrix_ multiplier is quite easy.  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/matrix_2x4.png" hspace="70" />  

And while the coefficients are much different than adjusting _Q_ with respect to _I_, the same hardware (the _2-by-2 multiplier)) can be used.

This is all well and good - but since we are dealing with _fixed point_ math inside of an FPGA, we need to be careful of overflow. If we determine that we want to rotate something, __psi__ is 45°, (or _pi/4 radians_),
since   
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/cos_pi.png" hspace="70" />,  
 
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_prime_q_prime.png" hspace="50" />,<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/q_prime_i_prime.png" />  
  
  
If you are just investigating _continuous tones_, this would be fine. However, since simple _CW tones_ don't really represent complex (I/Q) radio signals like _QPSK_, it's possible that the _I/Q_ may be close to the max of the resolution, for the _AD9361&trade;_ that would be 12 bits, or 1.11 bits (1 _sign_ bit, 11 _magnitude_ bits) result. For example:  If _I_ and _Q_ are both at _+1638_ (about 80% of full scale), the results of the corrected I' and Q' would be I' = 0 and Q' = 2317. Q' will overflow an 1.11 bit representation.

There are two solutions:
  - make the data path wider (which is what is done in the ADI designs, where we allow 16-bit results). This has a side effect of changing the scale of the device.  Results are no longer just 12 bits, but could be half a bit higher (as mentioned above, we could change the scale by a factor of _sqrt(2)_ or _1.41_, which could add almost 1/2 a bit of magnitude).
  - scaling down. While reducing the amplitude (which could throw away existing resolution) is always an issue, this does have the benefit of not changing the scale from ±1 (full scale will always be the same, no matter the rotation).

<p>To scale, it's just a matter of dividing by the gain, <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/sin_psi_cos_psi.png" align="top" /></p>  
  
<p>It's important to take the <i>absolute value</i>, to ensure that <img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/sin_psi_cos_psi_not_0.png" align="top"/> (which would happen otherwise at +135 degrees (+3/4π radians) or +315 (-45) degrees (-π/4 radians)). This translates into:</p>  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_prime_cos_psi2.png" hspace="70" />  
  
and  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/q_prime_sin_psi2.png" hspace="70" />  
  
OR  
  


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/i_prime_cos_psi3.png" hspace="70" />  
  
and  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/q_prime_sin_psi3.png" hspace="70" /> 
 
  
Which makes the matrix:  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/matrix_2x1.png" hspace="70" />  
  
  
The above can be used directly, depending on what sort of functions your math library has available (_sin_, _cos_, _tan_) and the amount of rotation that you will allow (the above is for ±180 degrees). You can re-write in terms of other _trig_ functions, but care must be taken to ensure that denominator never approaches zero.  
  

<br><br>  

__[Return to Synchronize Multiple AD9361 Devices](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libad9361iio-fmcomms5-ebz-multichip-sync)__  

<br>  

<!-- 
<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
-->
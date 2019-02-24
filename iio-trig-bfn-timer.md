# iio-trig-bfin-timer driver 


## Description  


This driver allows any _Blackfin_ system timer to be used as _IIO trigger_.
It supports trigger rates from 0Hz to 100kHz, in Hz resolution.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info2.PNG"  width="700" />  

## Adding Linux driver support  

Configure kernel with ___make menuconfig___ (alternatively use ___make xconfig___ or ___make qconfig___) 

<table>
<tr><td>
<pre>
Linux Kernel Configuration
	Device Drivers  --->
		[*] Staging drivers  --->
			<*>     Industrial I/O support  --->
			    --- Industrial I/O support
			    -*-   Enable ring buffer support within IIO
			    -*-     Industrial I/O lock free software ring
			    -*-   Enable triggered sampling support
			    
			    [--snip--]
			    
			          *** Triggers - standalone ***
			    < >   Periodic RTC triggers
			    < >   GPIO trigger
			    < >   SYSFS trigger
			    <*>   Blackfin TIMER trigger
</pre>
</td></tr></table>  


## Example platform device initialization  
  
One or multiple instances of this driver can be declared by adding appropriate platform device data.
An example is shown below:

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/example_dev_init1.PNG" width="650" />  
<br><br>  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/example_dev_init2.PNG" width="650" />  
<br><br>  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/example_dev_init3.PNG" width="650" />  
<br><br>  
  
## Driver testing  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info1.PNG" width="400" />  
<table><tr><td><pre>
$ cd sys/bus/iio/devices/  
$ ls  
device0                  device0:buffer0:event0   device1:buffer0:access0  
device0:buffer0          device1                  device1:buffer0:event0  
device0:buffer0:access0  device1:buffer0          trigger0  
</pre></td></tr></table>


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info1.PNG" width="400" />  
 <table><tr><td><pre>
$ cd trigger0
$ ls
name         subsystem    frequency  uevent                                
</pre></td></tr></table>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info1.PNG" width="400" />  
<table width="50%"><tr><td><pre>
$ cat name  
bfintmr3                                                                   
</pre></td></tr></table>

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info1.PNG" width="400" />  
<table width="50%"><tr><td><pre>
$ echo 1000 > frequency  
$ echo 0 > frequency                                                       
</pre></td></tr></table>


## More Information  

[IIO Documentation](https://git.kernel.org/pub/scm/linux/kernel/git/gregkh/staging.git/tree/drivers/staging/iio/Documentation?id=refs/heads/staging-next)   
  
<br><br>  
  
[__Return to IIO section__](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio)   

<br>  
<table><tr><td border="0"><i>Information from this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
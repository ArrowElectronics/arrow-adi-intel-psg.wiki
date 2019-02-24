___In progress___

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

<code c>
static struct platform_device *board_devices[] __initdata = {
	&iio_bfin_trigger
};
</code>


<code c>
static int __init board_init(void)
{
	[--snip--]
	
	platform_add_devices(board_devices, ARRAY_SIZE(board_devices));
	
	[--snip--]

	return 0;
}
arch_initcall(board_init);
</code>

====== Driver testing ======

<WRAP box bggreen><wrap info>This specifies any shell prompt running on the target</wrap>
<xterm>
root:/> **cd sys/bus/iio/devices/**
root:/sys/bus/iio/devices> **ls**
device0                  device0:buffer0:event0   device1:buffer0:access0
device0:buffer0          device1                  device1:buffer0:event0
device0:buffer0:access0  device1:buffer0          trigger0
</xterm></WRAP>


<WRAP box bggreen><wrap info>This specifies any shell prompt running on the target</wrap>
<xterm>
root:/sys/bus/iio/devices> **cd trigger0**
root:/sys/devices/trigger0> **ls**
name         subsystem    frequency  uevent
</xterm></WRAP>

<WRAP box bggreen><wrap info>This specifies any shell prompt running on the target</wrap>
<xterm>
root:/sys/devices/trigger0> **cat name**
bfintmr3
</xterm></WRAP>

<WRAP box bggreen><wrap info>This specifies any shell prompt running on the target</wrap>
<xterm>
root:/sys/devices/trigger0> **echo 1000 > frequency**
root:/sys/devices/trigger0> **echo 0 > frequency**
</xterm></WRAP>


====== More Information ======

 [[http://git.kernel.org/?p=linux/kernel/git/gregkh/staging-2.6.git;a=tree;f=drivers/staging/iio/Documentation;h=ff99af023edae354e50ca84812f6a6ae71de420c;hb=refs/heads/staging-next | IIO Documentation]]  
  
<br>  
<table><tr><td border="0"><i>Information from this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
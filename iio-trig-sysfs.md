# iio-trig-sysfs driver  


### Description  

This driver adds a trigger that can be invoked by writing the _sysfs_ file: _trigger_now_.
This approach can be valuable during automated testing or in situations where other trigger methods are not applicable.
For example no _RTC_ or spare _GPIOs_.  Last but not least, it allows user-space applications to produce triggers.

# Adding Linux driver support  

Configure kernel with ___make menuconfig___ (alternatively use ___make xconfig___ or ___make qconfig___)   
<table><tr><td><pre>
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
			    <*>   SYSFS trigger
			    < >   Blackfin TIMER trigger
</pre></td></tr></table>  


## sysfs trigger creation and removal  

When _sysfs_ trigger support is enabled in the kernel configuration, there will be a 
_/sys/bus/iio/devices/iio_sysfs_trigger/_ folder which can be used for _sysfs_ trigger management. The folder contains two files _add_trigger_ and _remove_trigger_. New sysfs triggers can be created by writing an ID to the _add_trigger_ file. E.g.  
  
    $ echo 0 > add_trigger  
  
This will create a new sysfs trigger, which you can access at _/sys/bus/iio/devices/iio:triggerX_, where _X_ is the trigger number. Typically it will be 0 for the first trigger, 1 for the second, etc. The name of the trigger will be _sysfstrigID_ where _ID_ is the value written to the _add_trigger_ file.
 
To remove a sysfs trigger, write the same ID used when registering it to the _remove_trigger_ file. E.g  
  
    $ echo 0 > remove_trigger  
  

# Driver testing  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/info1.PNG" width="400" />  
  
  

    $ cd sys/bus/iio/devices/  
    $ ls  
    iio:device0   iio:device1   iio:trigger0  
    $ cd iio:trigger0  
    $ ls  
    name   subsystem   trigger_now   uevent  
    $ cat name  
    sysfstrig0  
    $ echo 1 > trigger_now  
    $ echo 1 > trigger_now


## More Information  
  
[IIO Documentation](https://git.kernel.org/pub/scm/linux/kernel/git/gregkh/staging.git/tree/drivers/staging/iio/Documentation?id=refs/heads/staging-next)  
  
<br><br>  
  
[__Return to IIO section__](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio)  
  
<br>  

<table><tr><td border="0"><i>Information from this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
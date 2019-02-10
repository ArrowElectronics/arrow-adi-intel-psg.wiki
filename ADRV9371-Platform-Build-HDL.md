# Introduction

This section describes how to download the HDL design from the ADI github repository. The designs can be built by using *make* in a *shell* (**Nios II command shell** is preferred). The following steps describe how to do this.  A specific example would be

	make adrv9371.mitySOM_a10s
	
This will build the **platform designer** (formerly called *qsys*) and **quartus** projects and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project
  

### Follow these steps to...    
-  [launch a shell](#1---launch-a-shell)  
-  [obtain a clone of the ADI HDL repository](#2---clone-the-adi-hdl-repository) 
-  [execute the build](#3---execute-the-build)  

  
### 1 - Launch a Shell  
  

### 2 - Clone the ADI HDL repository  
&nbsp;&nbsp;&nbsp;&nbsp;a.  open a git shell such as Git BASH  
  
&nbsp;&nbsp;&nbsp;&nbsp;b.  navigate to a selected directory  
  
&nbsp;&nbsp;&nbsp;&nbsp;c.  git clone  [https://github.com/analogdevicesinc/hdl.git](https://github.com/analogdevicesinc/hdl.git)  
  
&nbsp;&nbsp;&nbsp;&nbsp;d.  Then exec the following...  

        cd hdl  
        git checkout hdl_2018_r1  



### 3 - Execute the build

&nbsp;&nbsp;&nbsp;&nbsp;  a. &nbsp;open a bash shell such as the nios2 command shell  
  
&nbsp;&nbsp;&nbsp;&nbsp;  b. &nbsp;cd to the hdl directory  
  
&nbsp;&nbsp;&nbsp;&nbsp;  c. &nbsp; make adrv9371x.mitysom_a10s  
  
<br><br>  


  
Return to [Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Build-the-Example-Design)  
  
Return to [ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)  












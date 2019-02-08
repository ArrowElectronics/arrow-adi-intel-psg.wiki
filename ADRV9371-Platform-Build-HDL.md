

# Building A Cloned HDL Project

### A typical project diagram looks like this:


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/generic_adi_base_design.png" width="800" />  


### The HDL block diagram for this specific project is shown below:   

    
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/AD9371_HDL_block_diag.png" width="800" />   
  
  
<br><br>
   
ADI uses _github_ as their open repository of choice.  All of their design source (hw & sw) is provided as clear readable text and is fully available to the public.  This includes their proprietary JESD204 Interface framework. Both hw and sw projects use a make driven flow. Hw project sources are comprised of tcl, make & hdl scripts.  HW project builds by end users are simple.  For example typing this in a shell:

	make <board_design>.<base_design>
	
...will build the qsys and quartus projects and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.  
  
An installation of ___Quartus Prime Standard___ is required to build the project (this project uses ___version 18.0.0___)
  

### Follow these steps to...  
-  [install quartus](#1---clone-the-adi-hdl-repository)  
-  [launch a shell](#2---launch-a-shell)  
-  [obtain a clone of the ADI HDL repository](#3---clone-the-adi-hdl-repository) 
-  [execute the build](#4---execute-the-build)  

<br><br>  
  
### 1 - Install Quartus  
-a
  
### 2 - Launch a Shell  
  

### 3 - Clone the ADI HDL repository  
&nbsp;&nbsp;&nbsp;&nbsp;a.  open a git shell such as Git BASH  
  
&nbsp;&nbsp;&nbsp;&nbsp;b.  navigate to a selected directory  
  
&nbsp;&nbsp;&nbsp;&nbsp;c.  git clone  [https://github.com/analogdevicesinc/hdl.git](https://github.com/analogdevicesinc/hdl.git)  
  
&nbsp;&nbsp;&nbsp;&nbsp;d.  Then exec the following...  

        cd hdl  
        git checkout hdl_2018_r1  



### 4 - Execute the build

&nbsp;&nbsp;&nbsp;&nbsp;  a. &nbsp;open a bash shell such as the nios2 command shell  
  
&nbsp;&nbsp;&nbsp;&nbsp;  b. &nbsp;cd to the hdl directory  
  
&nbsp;&nbsp;&nbsp;&nbsp;  c. &nbsp; make adrv9371x.mitysom_a10s  
  
<br><br>  

[Back to ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)  

  












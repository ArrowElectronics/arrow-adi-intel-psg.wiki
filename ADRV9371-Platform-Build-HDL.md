# Introduction

This section describes how to download the HDL design from the ADI github repository. The designs can be built by using *make* in a *shell* (**Nios II&trade; command shell** is preferred, as it is installed with the Quartus&trade; download, and has access to its environment). The following steps describe how to do this.  A specific example would be

	$ make adrv9371.mitySOM_a10s
	
This will build the **Platform Designer&trade;** (formerly called *QSys&trade;*) and **Quartus&trade;** projects, and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project
  

### Follow these steps to...    
-  [launch a shell](#1---launch-a-shell)  
-  [obtain a clone of the ADI HDL repository](#2---clone-the-adi-hdl-repository) 
-  [execute the build](#3---execute-the-build)  

  
### 1 - Launch a Shell  
- Open a Nios II&trade; command shell for Quartus Prime&trade; 18.0 from your install area:  
<br>    
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Nios_II_command_shell_select.png" width="700" />  
  
<br><br>  
The shell will look something like this:  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/NiosIICmdSh.PNG" width="700" /> 
  

### 2 - Clone the ADI HDL repository  
- create and navigate to a selected directory where the project will be stored  
  
        $ cd <path to ADRV9371 project location on your machine>
        $ mkdir <ADRV9371 projectname>
        $ cd <ADRV9371 projectname>  
 
  
- exec the clone command  
  
        $ git clone https://github.com/analogdevicesinc/hdl.git  

  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout hdl_2018_r1  



### 3 - Execute the build  

        $ make adrv9371x.mitysom_a10s  
  
The build can take a significant period of time to complete. Open and regularly refresh the adrv9371x_mitysom_a10s_quartus.txt file in a text editor to monitor progress. This is located in the hdl/projects/adrv9371x/mitysom_a10s subdirectory.

When this has completed use Quartus&trade; and Platform Designer&trade; to view the project.
  
<br>  

**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Build-the-Example-Design)**  
**[Return to ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)**  












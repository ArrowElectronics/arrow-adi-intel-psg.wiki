# Introduction

This section describes how to download the HDL design from the Critical Link github repository. The designs can be built by using *make* in a *shell* (**Nios II&reg; command shell** is preferred, as it is installed with the Quartus&reg; download, and has access to its environment). The following steps describe how to do this.  A specific example would be

	$ make adrv9371x.mitysom_a10s_gen2
	
This will build the **Platform Designer&reg;** (formerly called *QSys&reg;*) and **Quartus&reg;** projects, and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project
  
### Follow these steps to...    
-  [launch a shell](#1---launch-a-shell)  
-  [obtain a clone of the Critical Link HDL repository](#2---clone-the-critical-link-hdl-repository) 
-  [execute the build](#3---execute-the-build)  

  
### 1 - Launch a Shell  

- Open the NIOS II Command Shell.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Nios_II_command_shell_select.png" width="700" />  
  
<br><br>  
The shell will look something like this:  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/NiosIICmdSh.PNG" width="700" /> 
 

### 2 - Clone the Critical Link HDL repository  
- create and navigate to a selected directory where the project will be stored  
  
        $ cd <path to ADRV9375 project location on your machine>
        $ mkdir <ADRV9375 projectname>
        $ cd <ADRV9375 projectname>  
 
  
- exec the clone command  

  ___Note:___ Cloning the HDL project on a Windows&trade; PC requires a "git" command. If the NIOS II Command Shell does not recognize the "git" command, add "C:\Program Files\Git\cmd" to the PATH environment variable.
 
 
        $ git clone https://github.com/ArrowElectronics/hdl.git

  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R18.0_CL



### 3 - Execute the build  

  ___Note: Building the HDL for the ADRV9375 is identical to that of the ADRV9371 and therefore the ADRV9371 is used for both.___

        $ make adrv9371x.mitysom_a10s_gen2 
  
The build can take a significant period of time to complete. Open and regularly refresh the adrv9371x_mitysom_a10s_quartus.txt file in a text editor to monitor progress. This is located in the hdl/projects/adrv9371x/mitysom_a10s_gen2 subdirectory.

  
<br>  

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Build-Linux-&-the-Devicetree)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-Build-the-Example-Design)**  
**[Return to ADRV9375 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9375-Platform-User-Guide)**  












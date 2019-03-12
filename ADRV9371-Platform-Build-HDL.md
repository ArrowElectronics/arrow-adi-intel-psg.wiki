# Introduction

This section describes how to download the HDL design from the Critical Link github repository. The designs can be built by using *make* in a *shell* (**Nios II&trade; command shell** is preferred, as it is installed with the Quartus&trade; download, and has access to its environment). The following steps describe how to do this.  A specific example would be

	$ make adrv9371.mitySOM_a10s
	
This will build the **Platform Designer&trade;** (formerly called *QSys&trade;*) and **Quartus&trade;** projects, and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project
  
If using a Windows&trade; PC, cloning the HDL from Github requires a "git" command which is not available via the NIOS II Command Shell. A shell program such as [___Git Bash___](https://gitforwindows.org) may need to be downloaded and installed on the PC. If operating inside of the VM, the "git" command is already available.
 
### Follow these steps to...    
-  [launch a shell](#1---launch-a-shell)  
-  [obtain a clone of the ADI HDL repository](#2---clone-the-adi-hdl-repository) 
-  [execute the build](#3---execute-the-build)  

  
### 1 - Launch a Shell  
Open ___Git Bash___ in Windows&trade; or ___Terminal___ in the VM.

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/git_bash_icon.png" width="50" hspace="40"/> or 
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/vm_terminal.png" width="70" hspace="40"/>
<br>    

<!-- Commented for now  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Nios_II_command_shell_select.png" width="700" />  
  
<br><br>  
The shell will look something like this:  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/NiosIICmdSh.PNG" width="700" /> 
-->  

### 2 - Clone the Critical Link HDL repository  
- create and navigate to a selected directory where the project will be stored  
  
        $ cd <path to ADRV9371 project location on your machine>
        $ mkdir <ADRV9371 projectname>
        $ cd <ADRV9371 projectname>  
 
  
- exec the clone command  
  
        $ git clone https://github.com/dvincelette/hdl  

  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout cl_dev 



### 3 - Execute the build  

        $ make adrv9371x.mitysom_a10s  
  
The build can take a significant period of time to complete. Open and regularly refresh the adrv9371x_mitysom_a10s_quartus.txt file in a text editor to monitor progress. This is located in the hdl/projects/adrv9371x/mitysom_a10s subdirectory.

### 4 - Configure the A10 SX

When "make" step has completed, use Quartus&trade; and Platform Designer&trade; to view the project and configure the A10S on the MitySOM_A10S board.
  
<br>  

**[Return to Build the Example Design](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-Build-the-Example-Design)**  
**[Return to ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)**  












Notes: add prerequisites. eg Quartus installation.

# Building A Cloned HDL Project

### A typical project diagram looks like this:


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/generic_adi_base_design.png" width="800" />  


### The HDL block diagram for this specific project is shown below:   

    
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/AD9371_HDL_block_diag.png" width="800" />   
   
 
### Follow these steps to...  
-  [obtain a clone of the ADI HDL repository](#1---clone-the-adi-hdl-repository)     
-  [examine the repository structure](#2---examine-the-repository-file-structure)  
-  [examine the build process](#3---examine-the-build-process)  
-  [examine the files required for a project build](#4---examine-files-required-for-project-build)  
-  [copy an existing base_design/board design](#5---copy-an-existing-base_design-for-an-existing-board_design-project-to-a-new-folder-and-rename-it-to-create-a-new-one)  
-  [modify it to create a new one](#6---modify-the-copied-design-files-and-folders-to-complete-the-ad9371_mitysom_a10s-project)  
-  [execute the build](#7---execute-the-build)  

<br><br>
### 1 - Clone the ADI HDL repository  
&nbsp;&nbsp;&nbsp;&nbsp;a.  open a git shell such as Git BASH  
  
&nbsp;&nbsp;&nbsp;&nbsp;b.  navigate to a selected directory  
  
&nbsp;&nbsp;&nbsp;&nbsp;c.  git clone  [https://github.com/analogdevicesinc/hdl.git](https://github.com/analogdevicesinc/hdl.git)  
  
&nbsp;&nbsp;&nbsp;&nbsp;d.  Then exec the following...  

        cd hdl  
        git checkout hdl_2018_r1  


### 2 - Examine the repository file structure  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/repository_file_struct.png" width="800" />   

###  3 - Examine the build process  
  
A typical build command would be executed from a shell from the hdl directory.  Generically, it would look like this:  
    
    make <board_design>.<base_design>  

A specific example would be  
   
     make ad9371x.a10soc  

A **makefile** representing the **specific base design** for that particular **board design** is located in the **hdl/projects/<board_design>/<base_design> directory  
  
This makefile includes a generic project-altera.mk which will perform builds for all altera base board projects.  
<br><br>  
### 4 - Examine files required for project build  
  
The following **files** must be present for a **successful** build flow in these **specific** folders  
  

&nbsp;&nbsp;&nbsp;&nbsp; a. project/<board_design>/<base_design>

        system_top.v -top level verilog hdl file  
  
        system_qsys -top level qsys tcl file.  Qsys system is subdivided into three main sections  
            projects/common/<base_design>/<base_design>_system_qsys.tcl -common system peripherals such as hps component, hps ddr4, gpio, spi master, gpio etc  
            projects/common/<base_design>/<base_design>_plddr4_dacfifo_qsys.tcl -fpga ddr4 fifo user to buffer high speed data  
            projects/<board_design>/common/<board_design>_qsys.tcl -converter and jesd204b qsys system common to a board_design for multiple base_designs  

        system_project.tcl -quartus tcl build script including converter and jesd204b transceiver and converter specific assignments  
  
        system_constr.sdc -timequest constraints for the quartus project  
  
        Makefile - makefile for a base_design specific to a board_design  
  
&nbsp;&nbsp;&nbsp;&nbsp; b. projects/<board_design>/common  
        
        <board_design>_qsys.tcl - converter and jesd204b qsys system common to a board_design for multiple base_designs  
	
&nbsp;&nbsp;&nbsp;&nbsp; c. projects/common/<base_design>  		
            <base_design>_system_qsys.tcl - common system peripherals such as hps component, hps ddr4, gpio,  spi master, gpio etc

            <base_design>_system_assign.tcl - quartus assignments for common system peripherals such as hps component, hps ddr4, gpio,  spi master, gpio etc  

            <base_design>_plddr4_dacfifo_qsys.tcl - fpga ddr4 fifo used to buffer high speed data 
 

            <base_design>_plddr4_dacfifo_assign.tcl - quartus assignments for fpga ddr4 fifo used to buffer high speed data  

&nbsp;&nbsp;&nbsp;&nbsp; d. library/axi_<converter_component/s>  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In this case the ip exists  in the component folder library/axi_ad9371. It includes an axi_ad9371_hw.tcl qsys component definition file.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This is obviously a complex component.  
 
&nbsp;&nbsp;&nbsp;&nbsp; e. projects/scripts  

            adi_project_alt.tcl - tool revision and base_board specific build information    
  

### 5 - Copy an existing base_design for an existing board_design project to a new folder and rename it to create a new one  
&nbsp;&nbsp;&nbsp;&nbsp;  a. &nbsp;Select an appropriate name for the new base_design. Based on the Critical Link product  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; naming convention an example might be __mitysom_a10s__  
  
&nbsp;&nbsp;&nbsp;&nbsp;  b. &nbsp;In this instance the final design is based on arria 10 soc technology.  Copy  

            cp projects/ad9371x/a10soc projects/ad9371x/mitysom_a10s  
  
&nbsp;&nbsp;&nbsp;&nbsp;  c. &nbsp;Then  

            cp project/common/a10s0c project/common/mitysom_a10s  

&nbsp;&nbsp;&nbsp;&nbsp;  d. &nbsp;Change all file names from ***a10soc_*** to ***mitysom_a10s_***  
  
  
###  6 - Modify the copied design files and folders to complete the ad9371_mitysom_a10s project  
&nbsp;&nbsp;&nbsp;&nbsp;  a. &nbsp;edit project/scripts/adi_project_alt.tcl add an entry for __mitysom_a10s__  
  
&nbsp;&nbsp;&nbsp;&nbsp;  b. &nbsp;edit project/common/mitysom_a10s_system_qsys.tcl, project/common/mitysom_a10s_system_assign.tcl  
  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. modify the appropriate hps components to match the som, io_dedicated, io_shared, ddr controller settings  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ii. modify the associated quartus pin placement, io_standard, etc, assignments  

&nbsp;&nbsp;&nbsp;&nbsp;  c. &nbsp; edit project/common/mitysom_a10s_system_plddr4_dacfifo_qsys.tcl, project/common/mitysom_a10s_pldrdr4_assign.tcl 
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. modify appropriate fpga  ddr controller settings  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. modify associated quartus pin placement, io_standard etc assignments   
  
  
&nbsp;&nbsp;&nbsp;&nbsp;  d. &nbsp;edit project/ad9371x/mitysom_a10s files  
  
&nbsp;&nbsp;&nbsp;&nbsp;  e. &nbsp;edit the __Makefile__. change all ___a10soc___ references to ___mitysom_a10s___  
  
&nbsp;&nbsp;&nbsp;&nbsp;  f. &nbsp;edit the __system_qsys.tcl__ change all ___a10soc___ references to ___mitysom_a10s___  
  
&nbsp;&nbsp;&nbsp;&nbsp;  g. &nbsp;edit the __system_project.tcl__ change all ___a10soc___ references to ___mitysom_a10s___. modify pin location assignments etc
		
&nbsp;&nbsp;&nbsp;&nbsp;  h. &nbsp;edit the __system_top.v__ add or remove signals when porting from Intel PSG A10 SoC development kit to the MitySOM  development kit  
  
&nbsp;&nbsp;&nbsp;&nbsp;  i. &nbsp;edit the __system_constr.sdc__. modify clock definitions where necessary  

### 7 - Execute the build

&nbsp;&nbsp;&nbsp;&nbsp;  a. &nbsp;open a bash shell such as the nios2 command shell  
  
&nbsp;&nbsp;&nbsp;&nbsp;  b. &nbsp;cd to the hdl directory  
  
&nbsp;&nbsp;&nbsp;&nbsp;  c. &nbsp; make adrv9371x.mitysom_a10s  
  
  

[Back to ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)  

  












# Building A Cloned HDL Project

### A typical project diagram looks like this:


<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/generic_adi_base_design.png" width="800" />  



### The HDL block diagram for this specific project is shown below:   

    
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/AD9371_HDL_block_diag.png" width="800" />   
   
 
### Follow these steps to...  
-  [obtain a clone of the ADI HDL repository](#1-.-clone-the-adi-hdl-repository)     
-  [examine the repository structure](#examine-the-repository-file-structure)  
-  [examine the build process](#examine-the-build-process)  
-  [examine the files required for a project build](#examine-files-required-for-project-build)  
-  [copy an existing base_design/board design](#copy-an-existing-base_design-for-an-existing-board_design-project-to-a-new-folder-and-rename-it-to-create-a-new-one)  
-  [modify it to create a new one](#modify-the-copied-design-files-and-folders-to-complete-the-ad9371_mitysom_a10s-project)  
-  [testing](#testing-mode)  

<br><br><br> 
###  Clone the ADI HDL repository  
   a.  open a git shell such as Git BASH  
   b.  navigate to a selected directory  
   c.  git clone [https://github.com/analogdevicesinc/hdl.git](https://github.com/analogdevicesinc/hdl.git)  
   d.        cd hdl  
   e.        git checkout hdl_2018_r1  
<br><br>
###  Examine the repository file structure  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/repository_file_struct.png" width="800" />   

###  Examine the build process  
  
A typical build command would be executed from a shell from the hdl directory.  Generically, it would look like this:  
    **make <board_design>.<base_design>**  

A specific example would be  
    **make ad9371x.a10soc**  

A **makefile** representing the **specific base design** for that particular **board design** is located in the **hdl/projects/<board_design>/<base_design> directory  
  
This makefile includes a generic project-altera.mk which will perform builds for all altera base board projects.  
<br><br>  
### Examine files required for project build  
  
The following **files** must be present for a **successful** build flow in these **specific** folders  
####  a. project/<board_design>/<base_design>  

    system_top.v -top level verilog hdl file  
  
    system_qsys -top level qsys tcl file.  Qsys system is subdivided into three main sections  
        projects/common/<base_design>/<base_design>_system_qsys.tcl -common system peripherals such as hps component, hps ddr4, gpio, spi master, gpio etc  
        projects/common/<base_design>/<base_design>_plddr4_dacfifo_qsys.tcl -fpga ddr4 fifo user to buffer high speed data  
        projects/<board_design>/common/<board_design>_qsys.tcl -converter and jesd204b qsys system common to a board_design for multiple base_designs  

    system_project.tcl -quartus tcl build script including converter and jesd204b transceiver and converter specific assignments  
  
    system_constr.sdc -timequest constraints for the quartus project  
  
    Makefile - makefile for a base_design specific to a board_design  
  
#### b. projects/<board_design>/common  
        <board_design>_qsys.tcl - converter and jesd204b qsys system common to a board_design for multiple base_designs  
	
#### c. projects/common/<base_design>  		
        <base_design>_system_qsys.tcl - common system peripherals such as hps component, hps ddr4, gpio,  spi master, gpio etc

        <base_design>_system_assign.tcl - quartus assignments for common system peripherals such as hps component, hps ddr4, gpio,  spi master, gpio etc  

        <base_design>_plddr4_dacfifo_qsys.tcl - fpga ddr4 fifo used to buffer high speed data 
 

        <base_design>_plddr4_dacfifo_assign.tcl - quartus assignments for fpga ddr4 fifo used to buffer high speed data  

#### d. library/axi_<converter_component/s>  
  
  In this case the ip exists  in the component folder library/axi_ad9371. It includes an axi_ad9371_hw.tcl qsys component definition file. This is obviously a complex component.  
#### e. projects/scripts  
        adi_project_alt.tcl - tool revision and base_board specific build information      
<br><br>
Testing Mode










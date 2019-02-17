### Follow these steps to...      
-  [examine the repository structure](#1---examine-the-repository-file-structure)  
-  [examine the build process](#2---examine-the-build-process)  
-  [examine the files required for a project build](#3---examine-files-required-for-project-build)  
-  [copy an existing base_design/board design](#4---copy-an-existing-base_design-for-an-existing-board_design-project-to-a-new-folder-and-rename-it-to-create-a-new-one)  
-  [modify it to create a new one](#5---modify-the-copied-design-files-and-folders-to-complete-the-ad9371_mitysom_a10s-project)  
-  [execute the build](#6---execute-the-build)  

<br><br>
### 1 - Examine the repository file structure  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/repository_file_struct.png" width="800" />   

###  2 - Examine the build process  
  
A typical build command would be executed from a shell from the hdl directory.  Generically, it would look like this:  
    
    $ make <board_design>.<base_design>  

A specific example would be  
   
     $ make ad9371x.a10soc  

A **makefile** representing the specific **base design** for that particular **board design** is located in the **hdl/projects/<board_design>/<base_design> directory  
  
This makefile includes a generic project-altera.mk which will perform builds for all IntelPSG base board projects.  
<br><br>  
### 3 - Examine files required for project build  
  
The following files must be present for a successful build flow in these **specific** folders  
  

- project/<board_design>/base_design>  
    - system_top.v -top level verilog hdl file  
    - system_qsys -top level qsys tcl file.  Qsys system is subdivided into three main sections  
    - projects/common/<base_design>/<base_design>_system_qsys.tcl -common system peripherals such as hps component, hps ddr4, gpio, spi master, gpio etc  
    - projects/common/<base_design>/<base_design>_plddr4_dacfifo_qsys.tcl -fpga ddr4 fifo user to buffer high speed data  
    - projects/<board_design>/common/<board_design>_qsys.tcl -converter and jesd204b qsys system common to a board_design for multiple base_designs  
    - system_project.tcl -quartus tcl build script including converter and jesd204b transceiver and converter specific assignments  
    - system_constr.sdc -timequest constraints for the quartus project  
    - Makefile - makefile for a base_design specific to a board_design  
- projects/<board_design>/common  
     - <board_design>_qsys.tcl - converter and jesd204b qsys system common to a board_design for multiple base_designs  
- projects/common/<base_design>  		
    - <base_design>_system_qsys.tcl - common system peripherals such as hps component, hps ddr4, gpio,  spi master, gpio etc  
    - <base_design>_system_assign.tcl - quartus assignments for common system peripherals such as hps component, hps ddr4, gpio,  spi master, gpio etc  
    - <base_design>_plddr4_dacfifo_qsys.tcl - fpga ddr4 fifo used to buffer high speed data 
    - <base_design>_plddr4_dacfifo_assign.tcl - quartus assignments for fpga ddr4 fifo used to buffer high speed data  
- library/axi_<converter_component/s>  
    - In this case the ip exists  in the component folder library/axi_ad9371. It includes an axi_ad9371_hw.tcl qsys component definition file.  This is obviously a complex component.  
- projects/scripts  
    - adi_project_alt.tcl - tool revision and base_board specific build information    
  

### 4 - Copy an existing base_design for an existing board_design project to a new folder and rename it to create a new one  
- Select an appropriate name for the new base_design. Based on the Critical Link&trade; product naming convention an example might be __mitysom_a10s__  
  
- In this instance the final design is based on arria 10 soc technology.  Copy  

            $ cp projects/ad9371x/a10soc projects/ad9371x/mitysom_a10s  
  
- Then  

            $ cp project/common/a10s0c project/common/mitysom_a10s  

- Change all file names from ***a10soc_*** to ***mitysom_a10s_***  
  
  
###  5 - Modify the copied design files and folders to complete the _ad9371_mitysom_a10s_ project  
- edit _project/scripts/adi_project_alt.tcl_ add an entry for ___mitysom_a10s___  
- edit _project/common/mitysom_a10s_system_qsys.tcl_, and _project/common/mitysom_a10s_system_assign.tcl_  
    - modify the appropriate HPS components to match the som, _io_dedicated_, _io_shared_, and ddr controller settings  
    - modify the associated _Quartus_&trade; pin placement, _io_standard_, etc assignments  
- edit _project/common/mitysom_a10s_system_plddr4_dacfifo_qsys.tcl_, and _project/common/mitysom_a10s_pldrdr4_assign.tcl_  
    - modify appropriate FPGA  ddr controller settings  
    - modify associated _Quartus_&trade; pin placement, _io_standard_, etc assignments   
- edit _project/ad9371x/mitysom_a10s_ files  
- edit the __Makefile__. change all ___a10soc___ references to ___mitysom_a10s___  
- edit the __system_qsys.tcl__ change all ___a10soc___ references to ___mitysom_a10s___  
- edit the __system_project.tcl__ change all ___a10soc___ references to ___mitysom_a10s___  
    - modify pin location assignments, etc  
- edit the __system_top.v__ add or remove signals when porting from Intel PSG A10&trade; SoC development kit to the MitySOM&trade; development kit  
    - edit the __system_constr.sdc__. modify clock definitions where necessary  

### 6 - Execute the build
- Open a Nios II&trade; command shell for Quartus Prime&trade; 18.0 from your install area:  
<br>    
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Nios_II_command_shell_select.png" width="700" />  
  
<br><br>  
The shell will look something like this:  

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/NiosIICmdSh.PNG" width="700" /> 
  
- cd to the hdl directory  
  
          $ cd <path to ADRV9371 project location on your machine>/hdl  
  
- execute the build  
  
        $ make adrv9371x.mitysome_a10s  
  

<br><br>  
  

[Back to ADRV9371 Platform User Guide](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/ADRV9371-Platform-User-Guide)  

  












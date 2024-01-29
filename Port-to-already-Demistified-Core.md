## Porting an already DeMiSTified core (2024)

[DeMiSTify](https://github.com/robinsonb5/DeMiSTify)  is support code intended to assist in the porting of MiST FPGA cores to other target boards (Copyright (c) 2021 by Alastair M. Robinson).

What follows is a guide on how to add a target to an already DeMiSTified core.   For more details check [DeMiSTifying a MiST core](DeMiSTifying-a-MiST-core).

### Fork a DeMiSTified core 

* Look at those githubs to find an already deMiSTified core:

  * https://github.com/demistified

  * https://github.com/robinsonb5

  * https://github.com/rampa069

  * https://github.com/somhi

* Fork a MiST core to your GitHub account from the web interface (In this example we are forking Next186 core https://github.com/gyurco/Next186 into https://github.com/somhi/Next186)

* Clone forked project:

  ```sh
  #Choose either SSH or HTTPS
  #SSH (preferable)
  git clone --recursive git@github.com:somhi/Next186.git
  #HTTPS 
  git clone --recursive https://github.com/somhi/Next186.git
  # go to core folder which will be referred as the demistify (or root) folder
  cd Next186
  ```

  If you cloned the repo instead of forking it, you can use the github web interface to create your own fork of the MiST repo and then you can edit .git/config in your local clone so that origin points to your fork instead of mist-devel.  Then you can push to you fork.

### Prepare target folder

```sh
#copy board folder templates that you are going to port
cp -r DeMiSTify/templates/deca/ .
#Next is only needed ATM for some targets like deca, zxtres:
cp DeMiSTify/templates/demistify/defs_demistify .    
```

Look an existing target folder (reference) to adapt your template target folder:

* Look at reference top.qip and adapt new target top.qip to mimic that (except for the target_top file which will remain).

* Copy those files referenced in top.qip from reference target to new target (mostly plls).

* Adapt target_top.sv/vhd file if needed

* [currently only for deca & zxtres targets]  edit defs_demistify.v and substitute guest_top (lowercase) by guest's Mist top module name. Get the module name opening the top file usually in mist folder (e.g. *_MiST.sv) or from the component name in demistify_config_pkg.vhd	 

  

### Compile the project for your target

```sh
#From demistify/root do a make with BOARD target (deca, neptuno, uareloaded, atlas_cyc, ...).  If not specified it will compile for all targets defined in site.mk

#You might first try to compile for an already existing target (de10lite, neptuno) and see if there is any previous problem not related to your port.

#Create the project files and compile them.  
make BOARD=deca
#When asked just accept default settings with Enter key

#Init just creates the project so you can open it in Quartus and compile there
make BOARD=deca init

#You could also define more than one board if you want:
make BOARD=deca\ neptuno
```

* `make` will do `make init`, followed by `make compile` for all boards defined in the makefile.

* makefile recognizes commands "init" "compile" "firmware" and "firmware_clean". If you don't supply a command it does everything.

* When you do `make BOARD=deca` the scripts will generate a new Quartus project file in deca/ pulling together the files in project_files.rtl, the stuff in DeMistify/Boards/deca and the deca/top.qip file. When if finishes you will have the ported core inside the deca folder. Generated bitstream will be at deca/output_files.

  




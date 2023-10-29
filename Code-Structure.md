# This page describes the code structure of SCOAR

* SCOAR
    * Lib 
        *  utils
            * Description: This folder contains FORTRAN utitily codes and their compilation scripts
        *  exec
            * Description: This folder is for executables for various utilities 
        *  grids
            * Description: This folder is for grids
    * Model
        * ROMS 
            * Description: Here lies the ROMS source codes
        * WRF
            * Description: Here lies the WRF source codes
        * WW3
            * Description: Here lies the WW3 source codes

    * MATLAB_ROMS_PREPROCESSING
        * Grid
            * This folder contains the various shell scripts for creating 
                * ROMS grid from WRF grid
                * ROMS boundary conditions
                * ROMS initial conditions

    * Shell_20221128_ustww3
        * Description: This folder contains the shell scripts for coupling ROMS, WRF and WW3


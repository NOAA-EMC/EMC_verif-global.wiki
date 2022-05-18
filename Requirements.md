No building or compilation is needed of EMC_verif-global. The code can just be cloned from GitHub. However, there are necessary libraries and software needed, as well as built in support for the system you are running on. If you would like to have your system supported, please email the code manager.

### Libraries and Software
EMC_verif-global depends on the following prerequisities to be available on the system:
* workload management platform / scheduler - LSF or SLURM
* python version 3.6.3 or greater
    * os
    * datetime
    * sys
    * calendar
    * glob
    * re
    * subprocess
    * time
    * pandas
    * numpy
    * matplotlib
    * logging
    * warnings
    * itertools
    * netCDF4
    * cartopy
* MET version 9.1 (https://github.com/dtcenter/MET)
* METplus version 3.1.1 (https://github.com/dtcenter/METplus)
* NCEPLIBS-grib_util
* NCEPLIBS-prod_util
* NetCDF (Network Common Data Form)
* NetCDF Operators (NCO)

### Supported Machines
EMC_verif-global is supported on the following machines:
* WCOSS-Dell (Mars and Venus)
* WCOSS-Cray (Luna and Surge)
* WCOSS2 (Cactus and Dogwood)
* Hera
* Orion
* S4
* Jet
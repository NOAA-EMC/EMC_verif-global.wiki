EMC_verif-global has been connected within the Global Workflow to generate statistics for a user's experiment, once the experiment is completed users can run EMC_verif-global outside of the workflow to generate graphics and display them on RZDM.

### Computation of Statistics - Run Within the Global Workflow
The scripts, configuration files, and settings below are what are and found in the global workflow (https://github.com/NOAA-EMC/global-workflow)
1. Once a user runs their set up script for the global workflow (setup_expt.py or setup_expt_fcstonly.py), they can set if METplus verification is to be done or not in their experiment. In config.base, the variable "DO_METP" controls whether the METplus tasks will be incorporated into the workflow XML, and thus if they will run during the experiment. The default setting is "YES". This means the METplus tasks will be incorporated into the workflow XML, and thus run during the experiment by default.
2. config.metp
3. XML tasks
4. Output  

### Plotting of Statistics - Run Outside the Global Workflow
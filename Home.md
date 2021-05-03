# EMC_verif-global

This verification code supports verifying the atmospheric component of the Global Forecast System (GFS) using METplus. For more information on METplus, please see https://dtcenter.org/community-code/metplus.

### Code Manager
Mallory Row - @malloryprow / mallory.row@noaa.gov

For any issues or requests, please email the code manager.

### About EMC_verif-global

This package has been designed to initially recreated all the verification capabilities that were present within the VSDB Global Verification Package:
1. Grid-to-Grid Verification: The first step in this verification is producing regular and anomalous partial sums for various variables at various pressure levels, as well as surface fields. Gridded model forecasts are verified aganist a gridded analysis. The second step invloves creating statistical plots and scorecard from the archived regular and anomalous partial sum files. Additionally, these plots can be sent, along with a website template, to a web server for easy display.
2. Grid-to-Observations Verification: The first step in this verification is producing regular partial sums for various variables at various pressure levels, as well as surface fields. Gridded model forecasts are verified aganist observations. The second step invloves creating statistical plots from the archived regular partial sum files. Additionally, these plots can be sent, along with a website template, to a web server for easy display.
3. Precipitation Verification: The first step in this verification is producing contingency table counts for precipitation accumulations at various thresholds. Gridded model forecasts are verified against observations. At this time only 24 hour preciptation accumulations compared to CCPA are supported. The second step invloves creating statistical plots from the archived contingency table count files. Additionally, these plots can be sent, along with a website template, to a web server for easy display.
4. Satellite Verification: The first step in this verification is producing regular partial sums for SST and sea-ice coverage. Gridded model forecasts are verified against satellite analysis files. The second step involves creating statistical plots from the archive regular partial sum files. Additionally, these plots can be sent, along with a website template, to a web server for easy display.
5. Tropical Cyclone Verification: Track and intensity error are computed using the model forecast track data from the atcfunix files. Users can specify to use a model's atcfunix file or use the track data in the storm's a-deck file. B-deck files from the FTP National Hurricane Center and Joint Typhoon Warning Center are used as truth. Plots are created for individual storms, as well as basin means. Additionally, these plots can be sent, along with a website template, to a web server for easy display.
6. 2D Lat-Lon Maps Verification: Model forecasts for various variables are compared amongst other models and observations. The mean errors are displayed on a lat-lon grid as well as zonal means.
7. Data Assimilation Verification: Similar to the 2D lat-lon maps verification, but the model GDAS analysis increments and ensemble mean and spread are plotted.

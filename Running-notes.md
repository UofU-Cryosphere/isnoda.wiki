# Running notes
## UofU forked model components:
* [AWSM](https://github.com/UofU-Cryosphere/awsm)
* [SMRF](https://github.com/UofU-Cryosphere/smrf)
* [weather_forecast_retrieval](https://github.com/UofU-Cryosphere/weather_forecast_retrieval)

All other model components are in the latest released versions as of 2022-08-01 and available
on the [ARS GitHub](https://github.com/USDA-ARS-NWRC).

## Branches on the UofU forks:
* `ERW_wy_comparsion_202109`
   Code as used with GMD submission
* `ERW_solar_albedo`
   Current development

## General model execution:
* Download HRRR; script: [download_hrrr.sh](https://github.com/UofU-Cryosphere/isnoda/blob/master/scripts/HRRR/download_hrrr.sh)
* Extract 6th-hour forecast; script: [extract_precip.sh](https://github.com/UofU-Cryosphere/isnoda/blob/master/scripts/HRRR/extract_precip.sh)
* Run Katana; script: [katana.slurm](https://github.com/UofU-Cryosphere/isnoda/blob/master/scripts/katana/katana.slurm)
* Run first day of water year: script: [run_first_day.sh](https://github.com/UofU-Cryosphere/isnoda/blob/master/scripts/iSnobal/run_first_day.sh)
* Run model: script: [iSnobal.slurm](https://github.com/UofU-Cryosphere/isnoda/blob/master/scripts/iSnobal/iSnobal.slurm)
* Compact SMRF output for faster analysis; script: [iSnobal-SMRF.slurm](https://github.com/UofU-Cryosphere/isnoda/blob/master/scripts/iSnobal/iSnobal-SMRF.slurm)
* Use SMRF linker for possible model re-runs: script: [SMRF_linker.sh](https://github.com/UofU-Cryosphere/isnoda/blob/master/scripts/iSnobal/SMRF_linker.sh)


## Steps in current development:
### For all runs
* Execute base line model with `ERW_wy_comparsion_202109` branch
* Extract TCDC from HRRR; generate `cloud_factor.nc` as model input
* Extract DSWRF from HRRR

### For SMRF albedo
* Generate `net_solar.nc` from HRRR DSWRF and SMRF albedo as model input
* Execute model with `ERW_solar_albedo` branch

### For MODIS albedo
* Extract albedo from MODIS; prepare file cropped to model domain
* Generate `net_solar.nc` from HRRR DSWRF and MODIS albedo

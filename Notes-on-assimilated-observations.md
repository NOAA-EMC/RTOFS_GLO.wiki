* [This script](https://github.com/NOAA-EMC/RTOFS_GLO/blob/develop/ush/rtofs_ncoda_prep_sfc_sfcr_prof.sh) creates _dumps_ from tanks using `dumpjb`.

  Example path to a data tank that contains [C-star Oshen data](https://research.noaa.gov/noaa-and-partners-deploy-mini-ocean-robots-to-collect-hurricane-data/): `/lfs/h1/ops/prod/dcom/20260929/b001/xx120/`

* An alternative approach is to look up dumps (from tanks): 
  - Real time `/lfs/h1/ops/prod/com/obsproc/v1.2/gdas.yyyymm*`
  - Saved to: `/lfs/h2/emc/dump/noscrub/dump/gdas.*`
  - On HPSS (tape/archive): `/NCEPPROD/hpssprod/runhistory/rh${yyyy}/${yyyy}${mm}/${yyyy}${mm}*/dcom_${yyyy}${mm}*.tar`

This page lists URLs/source to download grid and bathymetry files used in RTOFS.

### [v2.5 (in production since Jul 29, 2025)](https://www.weather.gov/media/notification/pdf_2025/scn25-47_updated_RTOFS_V.2.5.0_aaa.pdf):
- [Bathymetry](https://data.hycom.org/datasets/GLBb0.08/expt_93.0/topo/), see `depth_GLBb0.08_09*`
- [Grid](https://data.hycom.org/datasets/GLBb0.08/expt_93.0/topo/), see `regional.grid*`
- Note: The `.a, .b` contain data and metadata respectively (_archive_ format), if you do not know how to work with those files, try `.nc`

### [v3.0 (will replace v2.5, TBD date)](https://www.weather.gov/media/notification/pdf_2026/pns26-17_RTOFS_v3.pdf):
- It will be based on the [UFS-weather-model](https://ufs-weather-model.readthedocs.io/en/develop/Introduction.html) infrastructure.
- [This page](https://ufs-weather-model.readthedocs.io/en/develop/InputsOutputs.html#input-files) explains **fix files**; see for [the ocean](https://ufs-weather-model.readthedocs.io/en/develop/InputsOutputs.html#mom6-fixfiles).
- Though `0.08`-deg files are not listed there, they are similar to `0.25`-deg files; they were introduced [via this issue/PR.](https://github.com/NOAA-EMC/global-workflow/issues/4446) They can be found in the following paths:
  - WCOSS2: `/lfs/h2/emc/global/noscrub/emc.global/FIX/fix/mom6/20250128/008/`; The `date`, e.g., `20250128` changes as the fix files get updated periodically.
  - Gaea C6: `/gpfs/f6/drsa-precip3/world-shared/role.glopara/fix/mom6/20250128/008/`
  - Ursa: `/scratch3/NCEPDEV/global/role.glopara/fix/mom6/20250128/008/`
  - [S3 bucket](https://noaa-nws-global-pds.s3.amazonaws.com/index.html#fix/mom6/20250128/008/)
- See full list of fix file [paths/URLs available here.](https://docs.google.com/spreadsheets/d/1BeIvcz6TO3If4YCqkUK-oz_kGS9q2wTjwLS-BBemSEY/edit?gid=526608225#gid=526608225)
- For sake of diagnostics, we require detailed information regarding [certain variables.](https://github.com/NOAA-GFDL/MOM6-examples/blob/a5ebafec64c12f308d9f740ce40be1c1bfddd25a/ice_ocean_SIS2/OM4_025/diag_table.MOM6#L38-L67) An **`ocean_static.nc`** has been saved on the HPSS, fetch it via:`hsi get /NCEPDEV/emc-ocean/5year/Santha.Akella/ocean_static/rtofs.v3_proto/ocean_static.nc`
  - **Note:** A similar file, but for runs made at p025 resolution is also available at: `/NCEPDEV/emc-ocean/5year/Santha.Akella/ocean_static/gfs_v17/`


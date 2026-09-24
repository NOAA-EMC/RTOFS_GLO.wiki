Following 3 options:

1. Data from _today_ and _yesterday_ are available via the [NCEP NOMADS server.](https://nomads.ncep.noaa.gov/pub/data/nccf/com/rtofs/prod/) Note that the data from _today_ is typically pushed after 1700 UTC.
2. [NODD](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.noaa.gov/information-technology/open-data-dissemination&ved=2ahUKEwjM05Psg6yPAxWWFmIAHauNJlgQFnoECAwQAQ&usg=AOvVaw0mGHfJisTNig68g5xsRL1Z) at the [S3 bucket](https://noaa-nws-rtofs-pds.s3.amazonaws.com/index.html) which has past year or so - _current date_.
2. If data from **many** past years (that is not beyond what is available at the S3 bucket), then one can try the [NESCC HPSS](https://docs.rdhpcs.noaa.gov/data/storage.html#nescc-hpss) with the needed credentials; details are following.

On the NESCC HPSS, the path to:
- **Restarts** can be found at: `/NCEPPROD/hpssprod/runhistory/rh{yyyy}/{yyyymm}/{yyyymmdd}/com_rtofs_{version}_rtofs.{yyyymmdd}.restart.tar`
One needs to know the version number of RTOFS for any date (`yyyymmdd`). For that use [this information.](https://github.com/NOAA-EMC/RTOFS_GLO/issues/56#issuecomment-3422479383)
- Other files such as the following, can be found at: `dir=/NCEPPROD/5year/hpssprod/runhistory/rh{yyyy}/{yyyymm}/{yyyymmdd}/`.
  - Observations (after quality control): `${dir}/com_rtofs_{version}_rtofs.{yyyymmdd}.ncoda.tar`.
  - Background and analysis states: `${dir}/com_rtofs_{version}_rtofs.{yyyymmdd}.ncodavar.tar`.
  - Forecasts and nowcast files: 
    - Ocean: `${dir}/com_rtofs_{version}_rtofs.{yyyymmdd}.ab.tar`.
    - Sea ice: `/NCEPPROD/1year/hpssprod/runhistory/rh{yyyy}/{yyyymm}/{yyyymmdd}/com_rtofs_{version}_rtofs.{yyyymmdd}.nc.tar`; note the shorter (1-year) retention period.

# Remarks:
The RTOFS [contributors](https://github.com/NOAA-EMC/RTOFS_GLO/graphs/contributors) can help only with the data on the NCEP NOMADS server.
  
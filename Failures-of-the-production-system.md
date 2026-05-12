# Criteria and procedures are listed [here.](https://www2.pmb.ncep.noaa.gov/wiki/index.php/Special_Procedures#RTOFS)

# With access to the WCOSS-2 production machine, do the following:
1. Locate the log files, for e.g., `/lfs/h1/ops/prod/output/20260512/*rtofs*step1*` :arrow_left: these logs are available on both dev and prod machines (copied/transferred from prod to dev).

2. Locate the `$DATA` (or, workdir), for e.g.,
```
santha.akella@clogin04:~> grep 'DATA=/' /lfs/h1/ops/prod/output/20260512/rtofs_global_forecast_step1.o116298121
0 + export DATA=/lfs/f1/ops/prod/tmp/rtofs_global_forecast_step1_v2.5.4_prod/rtofs_global_forecast_step1.116298121.dbqs01
0 + DATA=/lfs/f1/ops/prod/tmp/rtofs_global_forecast_step1_v2.5.4_prod/rtofs_global_forecast_step1.116298121.dbqs01
```

Note that this path is visible only on prod machine.

3. Look inside the path of the failed job to get details.
For e.g., `/lfs/f1/ops/prod/tmp/rtofs_global_forecast_step1_v2.5.4_prod/rtofs_global_forecast_step1.116298121.dbqs01/` 


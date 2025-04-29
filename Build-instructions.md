Welcome to the RTOFS_GLO wiki!

# To build [RTOFS](https://github.com/NOAA-EMC/RTOFS_GLO/)
- Follow steps listed [here](https://github.com/NOAA-EMC/RTOFS_GLO/blob/develop/README.md)

# To build [HYCOM-tools](https://github.com/HYCOM/HYCOM-tools)

1. Clone [RTOFS](https://github.com/NOAA-EMC/RTOFS_GLO): `git clone --recursive git@github.com:NOAA-EMC/RTOFS_GLO.git`
2. Change dir to where HYCOM_tools: `cd RTOFS_GLO/sorc/HYCOM_tools.fd/`
3. Edit `Make_ncdf.src` and `Make_all.src` ; see below.
4. Build: `csh ./Make_ncdf.csh |& tee Make.log`

## Edits to `Make_all.src`:

Set: `setenv ARCH intelIF`

## Edits `Make_ncdf.src`:

Comment out `Cray systems, with ftn = ifort` and instead uncomment 
` --- NOAA WCOSS-2 systems with ifort:`, i.e. following:

```
#module load envvar/1.0 intel/19.1.3.304 module load PrgEnv-intel/8.1.0 craype/2.7.10 netcdf/4.7.4
#setenv NCDFC  /apps/prod/hpc-stack/intel-19.1.3.304/netcdf/4.7.4/
#setenv NCDF   /apps/prod/hpc-stack/intel-19.1.3.304/netcdf/4.7.4/
#setenv EXTRANCDF `nf-config --flibs`
```

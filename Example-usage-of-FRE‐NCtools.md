To generate:
- `ocean_mosaic.nc`
- `grid_spec.nc`

I will use acron as an example; installation of FREE-NCtools is covered [here.](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Build-FRE%E2%80%90NCtools-on-wcoss%E2%80%902) You are expected to make changes as needed!

1. New directory:
```
mkdir -p /lfs/h1/emc/couple/noscrub/santha.akella/data/fix
cd /lfs/h1/emc/couple/noscrub/santha.akella/data/fix
```

2. Get a copy of all needed files:
```
cp /lfs/h2/emc/global/noscrub/emc.global/FIX/fix/mom6/20250128/008/* .
```

3. Load modules; see (5)- (7):
```
santha.akella@alogin01:~/large_fs/data/fix> ml

Currently Loaded Modules:
  1) craype-x86-rome (H)   2) libfabric/2.6.0   3) craype-network-ofi (H)   4) envvar/1.0

  Where:
   H:  Hidden Module

santha.akella@alogin01:~/large_fs/data/fix> ml intel netcdf
santha.akella@alogin01:~/large_fs/data/fix> ml

Currently Loaded Modules:
  1) craype-x86-rome (H)   2) libfabric/2.6.0   3) craype-network-ofi (H)   4) envvar/1.0   5) intel/19.1.3.304   6) hdf5/1.10.6   7) netcdf/4.7.4

  Where:
   H:  Hidden Module
```

# Fix 1: Regenerate `ocean_mosaic.nc` because it used `regional.mom6.nc` instead of `ocean_hgrid.nc`.

```
santha.akella@alogin01:~/large_fs/data/fix> ls -lh
total 5.4G
-rw-r--r-- 1 santha.akella couple  793M Sep 10 14:32 chl_mom6.nc
-rw-r--r-- 1 santha.akella couple   22K Sep 10 14:32 grid_spec.nc
-rw-r--r-- 1 santha.akella couple  1.6K Sep 10 14:32 mom6_vgrid.nc
-rw-r--r-- 1 santha.akella couple  2.7G Sep 10 14:32 ocean_hgrid.nc
-rw-r--r-- 1 santha.akella couple  114M Sep 10 14:32 ocean_mask.nc
-rw-r--r-- 1 santha.akella couple   20K Sep 10 14:32 ocean_mosaic.nc
-rw-r--r-- 1 santha.akella couple  114M Sep 10 14:32 ocean_topog.nc
-rw-r--r-- 1 santha.akella couple 1019M Sep 10 14:32 runoff.daitren.clim.0.08deg.nc
-rw-r--r-- 1 santha.akella couple  793M Sep 10 14:32 sss_mom6.nc
-rw-r--r-- 1 santha.akella couple  6.0M Sep 10 14:32 tidal_amplitude.nc
santha.akella@alogin01:~/large_fs/data/fix> 
santha.akella@alogin01:~/large_fs/data/fix> ncdump -h ocean_mosaic.nc 
netcdf ocean_mosaic {
dimensions:
	ntiles = 1 ;
	ncontact = 2 ;
	string = 255 ;
variables:
	char mosaic(string) ;
		mosaic:standard_name = "grid_mosaic_spec" ;
		mosaic:children = "gridtiles" ;
		mosaic:contact_regions = "contacts" ;
		mosaic:grid_descriptor = "" ;
	char gridlocation(string) ;
		gridlocation:standard_name = "grid_file_location" ;
	char gridfiles(ntiles, string) ;
	char gridtiles(ntiles, string) ;
	char contacts(ncontact, string) ;
		contacts:standard_name = "grid_contact_spec" ;
		contacts:contact_type = "boundary" ;
		contacts:alignment = "true" ;
		contacts:contact_index = "contact_index" ;
		contacts:orientation = "orient" ;
	char contact_index(ncontact, string) ;
		contact_index:standard_name = "starting_ending_point_index_of_contact" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_version = "$Name: fre-nctools-bronx-10 $" ;
		:history = "make_solo_mosaic --num_tiles 1 --dir . --mosaic_name ocean_mosaic --tile_file regional.mom6.nc --periodx 360" ;
}
```

Do the following:
```
santha.akella@alogin01:~/large_fs/data/fix> mv ocean_mosaic.nc ocean_mosaic.nc-OLD
santha.akella@alogin01:~/large_fs/data/fix> /lfs/h1/emc/couple/noscrub/santha.akella/FRE-NCtools-15Jan2026/bin/make_solo_mosaic --num_tiles 1 --dir . --mosaic_name ocean_mosaic --tile_file ocean_hgrid.nc --periodx 360
NOTE from make_solo_mosaic: there are 2 contacts (align-contact)
congratulation: You have successfully run make_solo_mosaic
```

Proof that it is now corrected:
```
santha.akella@alogin01:~/large_fs/data/fix> ncdump -h ocean_mosaic.nc 
netcdf ocean_mosaic {
dimensions:
	ntiles = 1 ;
	ncontact = 2 ;
	string = 255 ;
variables:
	char mosaic(string) ;
		mosaic:standard_name = "grid_mosaic_spec" ;
		mosaic:children = "gridtiles" ;
		mosaic:contact_regions = "contacts" ;
		mosaic:grid_descriptor = "" ;
	char gridlocation(string) ;
		gridlocation:standard_name = "grid_file_location" ;
	char gridfiles(ntiles, string) ;
	char gridtiles(ntiles, string) ;
	char contacts(ncontact, string) ;
		contacts:standard_name = "grid_contact_spec" ;
		contacts:contact_type = "boundary" ;
		contacts:alignment = "true" ;
		contacts:contact_index = "contact_index" ;
		contacts:orientation = "orient" ;
	char contact_index(ncontact, string) ;
		contact_index:standard_name = "starting_ending_point_index_of_contact" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_release_version = "2024.05.02" ;
		:git_hash = "5aae555912079e61137c0818ea015dac70441283" ;
		:creationtime = "Thu Sep 10 14:48:58 2026" ;
		:hostname = "alogin01" ;
		:history = "/lfs/h1/emc/couple/noscrub/santha.akella/FRE-NCtools-15Jan2026/bin/make_solo_mosaic --num_tiles 1 --dir . --mosaic_name ocean_mosaic --tile_file ocean_hgrid.nc --periodx 360" ;
}

```

# Fix 2: Regenerate `grid_spec.nc` using the above generated mosaic:

```
santha.akella@alogin01:~/large_fs/data/fix> /lfs/h1/emc/couple/noscrub/santha.akella/FRE-NCtools-15Jan2026/bin/make_quick_mosaic --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec --ocean_topog ocean_topog.nc 
cp: './ocean_mosaic.nc' and 'ocean_mosaic.nc' are the same file
cp ./ocean_hgrid.nc ocean_hgrid.nc 
cp: './ocean_hgrid.nc' and 'ocean_hgrid.nc' are the same file

NOTE from make_coupler_mosaic: the ocean land/sea mask will be determined by field depth from file ocean_topog.nc
mosaic_file is grid_spec.nc

***** Congratulation! You have successfully run make_quick_mosaic
```

Validity proof:

```
santha.akella@alogin01:~/large_fs/data/fix> ncdump -h grid_spec.nc
netcdf grid_spec {
dimensions:
	string = 255 ;
	nfile_aXo = 1 ;
	nfile_aXl = 1 ;
	nfile_lXo = 1 ;
variables:
	char atm_mosaic_dir(string) ;
		atm_mosaic_dir:standard_name = "directory_storing_atmosphere_mosaic" ;
	char atm_mosaic_file(string) ;
		atm_mosaic_file:standard_name = "atmosphere_mosaic_file_name" ;
	char atm_mosaic(string) ;
		atm_mosaic:standard_name = "atmosphere_mosaic_name" ;
	char lnd_mosaic_dir(string) ;
		lnd_mosaic_dir:standard_name = "directory_storing_land_mosaic" ;
	char lnd_mosaic_file(string) ;
		lnd_mosaic_file:standard_name = "land_mosaic_file_name" ;
	char lnd_mosaic(string) ;
		lnd_mosaic:standard_name = "land_mosaic_name" ;
	char ocn_mosaic_dir(string) ;
		ocn_mosaic_dir:standard_name = "directory_storing_ocean_mosaic" ;
	char ocn_mosaic_file(string) ;
		ocn_mosaic_file:standard_name = "ocean_mosaic_file_name" ;
	char ocn_mosaic(string) ;
		ocn_mosaic:standard_name = "ocean_mosaic_name" ;
	char ocn_topog_dir(string) ;
		ocn_topog_dir:standard_name = "directory_storing_ocean_topog" ;
	char ocn_topog_file(string) ;
		ocn_topog_file:standard_name = "ocean_topog_file_name" ;
	char aXo_file(nfile_aXo, string) ;
		aXo_file:standard_name = "atmXocn_exchange_grid_file" ;
	char aXl_file(nfile_aXl, string) ;
		aXl_file:standard_name = "atmXlnd_exchange_grid_file" ;
	char lXo_file(nfile_lXo, string) ;
		lXo_file:standard_name = "lndXocn_exchange_grid_file" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_release_version = "2024.05.02" ;
		:git_hash = "5aae555912079e61137c0818ea015dac70441283" ;
		:creationtime = "Thu Sep 10 15:06:10 2026" ;
		:hostname = "alogin01" ;
		:history = "/lfs/h1/emc/couple/noscrub/santha.akella/FRE-NCtools-15Jan2026/bin/make_quick_mosaic --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec --ocean_topog ocean_topog.nc" ;
}

```
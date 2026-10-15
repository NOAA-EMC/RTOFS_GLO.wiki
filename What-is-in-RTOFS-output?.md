# How to get RTOFS output?

See [this page.](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Where-can-I-find-RTOFS-data%3F)

## Description of the info:
- Refers to the data files from the [NCEP NOMADS server.](https://nomads.ncep.noaa.gov/pub/data/nccf/com/rtofs/prod/)

# RTOFS Global NetCDF Output

## Data Access & Directory Structure
RTOFS operational output files are hosted on the NCEP NOMADS server. The data is organized in daily directories based on the model initialization date.

* **Base URL:** `https://nomads.ncep.noaa.gov/pub/data/nccf/com/rtofs/prod/`
* **Directory Template:** `rtofs.YYYYMMDD/` (e.g., `rtofs.20260730/`)

> **Note:** This documentation strictly covers the NetCDF (`.nc`) files provided by RTOFS. GRIB2 and raw archive files (`.a` / `.b` / `.tgz`) are also present in the directory but are not detailed here.

---

## File Naming Convention
RTOFS NetCDF files follow a consistent naming template indicating the spatial coverage, time offset, and variable type.

**Template:** 
`rtofs_glo_[grid]_[offset]_[frequency/description].nc`

* **`[grid]`**: Indicates dimensionality. 
  * `2ds`: 2D Surface/Global fields
  * `3dz`: 3D Volume fields (depth-interpolated)
* **`[offset]`**: Indicates the forecast or nowcast hour.
  * `f***`: **Forecast** hour (e.g., `f024` = +24 hours from initialization)
  * `n***`: **Nowcast/Hindcast** hour (e.g., `n012` = -12 hours prior to initialization)
* **`[description]`**: Indicates the variables contained (e.g., `prog`, `diag`, `ice`, `3ztio`).

---

## NetCDF File Inventory

Based on the daily operational output, the following `.nc` files are generated:

### 1. 2D Surface Fields (Global)
These files contain 2-dimensional fields spanning the entire global domain. Forecasts (`f`) run out to 192 hours, and Nowcasts (`n`) cover the preceding 24 hours.

| File Suffix | Frequency | Content / Variables |
| :--- | :--- | :--- |
| `*_diag.nc` | 1-hrly (to f072), 3-hrly (to f192) | **Diagnostics:** Sea Surface Height (SSH), Barotropic velocities. |
| `*_prog.nc` | 1-hrly (to f072), 3-hrly (to f192) | **Prognostics:** Sea Surface Temperature (SST), Sea Surface Salinity (SSS), Mixed layer depth, Surface U/V velocities. |
| `*_ice.nc` | 1-hrly (to f072), 3-hrly (to f192) | **Ice Fields:** Ice coverage, Ice thickness. |

* **Forecast Examples:** `rtofs_glo_2ds_f000_prog.nc` through `rtofs_glo_2ds_f192_prog.nc`
* **Nowcast Examples:** `rtofs_glo_2ds_n000_prog.nc` through `rtofs_glo_2ds_n024_prog.nc`

### 2. 3D Volume Fields (Global Daily)
These files contain 3-dimensional data (including depth layers) for the global domain, output at daily (24-hour) intervals up to f192.

| File Suffix | Frequency | Content / Variables |
| :--- | :--- | :--- |
| `*_daily_3ztio.nc` | 24-hrly | **Temperature** (3D) |
| `*_daily_3zsio.nc` | 24-hrly | **Salinity** (3D) |
| `*_daily_3zuio.nc` | 24-hrly | **U-Velocity** (3D) |
| `*_daily_3zvio.nc` | 24-hrly | **V-Velocity** (3D) |

* **Forecast Examples:** `rtofs_glo_3dz_f024_daily_3ztio.nc`
* **Nowcast Examples:** `rtofs_glo_3dz_n024_daily_3ztio.nc`

### 3. 3D Volume Fields (Regional High-Resolution)
These files contain 3-dimensional fields output at a 6-hourly frequency specifically targeted at coastal regions with high vertical resolution (`hvr`).

| File Suffix | Frequency | Region |
| :--- | :--- | :--- |
| `*_6hrly_hvr_US_east.nc` | 6-hrly | US East Coast / Atlantic |
| `*_6hrly_hvr_US_west.nc` | 6-hrly | US West Coast / Pacific |
| `*_6hrly_hvr_alaska.nc` | 6-hrly | Alaska Region |

* **Forecast Examples:** `rtofs_glo_3dz_f006_6hrly_hvr_US_east.nc`
* **Nowcast Examples:** `rtofs_glo_3dz_n006_6hrly_hvr_US_east.nc`


## 2D Surface/Global Fields (`2ds`)

The 2D surface files share a common global high-resolution grid. 

**Common Dimensions:**
* `MT`: Time (Unlimited)
* `Y`: 3298 (Latitude dimension)
* `X`: 4500 (Longitude dimension)

**Common Coordinate Variables:**
* `Latitude` (degrees_north)
* `Longitude` (degrees_east, 0 to 360)
* `Date` (day as %Y%m%d.%f)

---

### 1. Diagnostics (`_diag.nc`)
Contains 2-dimensional sea surface height, barotropic velocities, and layer thicknesses.

| Variable | Standard Name | Units | Description |
| :--- | :--- | :--- | :--- |
| `ssh` | `sea_surface_elevation` | m | Sea surface height |
| `u_barotropic_velocity` | `barotropic_eastward_sea_water_velocity` | m/s | Barotropic U-velocity (eastward) |
| `v_barotropic_velocity` | `barotropic_northward_sea_water_velocity` | m/s | Barotropic V-velocity (northward) |
| `surface_boundary_layer_thickness` | *None* | m | Surface boundary layer thickness |
| `mixed_layer_thickness` | `ocean_mixed_layer_thickness` | m | Ocean mixed layer thickness |

---

### 2. Prognostics (`_prog.nc`)
Contains 2-dimensional sea surface temperature, salinity, density, and surface velocities.
*Note: Includes a `Layer` dimension of size 1 (representing the surface layer).*

| Variable | Standard Name | Units | Description |
| :--- | :--- | :--- | :--- |
| `sst` | `sea_surface_temperature` | degC | Sea surface temperature |
| `sss` | `sea_surface_salinity` | psu | Sea surface salinity |
| `u_velocity` | `eastward_sea_water_velocity` | m/s | Surface U-velocity (eastward) |
| `v_velocity` | `northward_sea_water_velocity` | m/s | Surface V-velocity (northward) |
| `layer_density` | `sea_water_potential_density` | sigma | Sea water potential density |

---

### 3. Ice Fields (`_ice.nc`)
Contains 2-dimensional fields describing sea ice characteristics and movement.

| Variable | Standard Name | Units | Description |
| :--- | :--- | :--- | :--- |
| `ice_coverage` | `ice_coverage` | *unitless* (0 to 1) | Fractional ice coverage |
| `ice_thickness` | `ice_thickness` | m | Ice thickness |
| `ice_temperature` | `ice_temperature` | degC | Ice temperature |
| `ice_uvelocity` | `ice_uvelocity` | m/s | Ice U-velocity (eastward) |
| `ice_vvelocity` | `ice_vvelocity` | m/s | Ice V-velocity (northward) |


### Nowcast Files (`n***`)
The Nowcast/Hindcast files (e.g., `rtofs_glo_2ds_n000_prog.nc` to `n024`) share the exact same grid, dimensions, and variables as their Forecast counterparts. The files are output at 1-hourly intervals, mapping incrementally backward from the model initialization time.

> **⚠️ Known Anomaly: Internal Time Coordinates in Ice Files (`_ice.nc`)**
> In the `_prog.nc` and `_diag.nc` files, the internal time variables correctly reflect the valid time of the data (e.g., at `f192`, `MT = 45876` and `Date = 20260808.0000`). 
> 
> However, in the **`_ice.nc`** files, the internal time variables are strictly unpopulated. `MT` is statically set to `0`, and `Date` defaults to the epoch origin (`19001230.0000`). When parsing `_ice.nc` files, users must derive the valid time dynamically from the filename's forecast/nowcast offset (e.g., `f192`) and the directory's initialization date, rather than relying on the internal NetCDF time variables.


## 3D Volume Fields (`3dz`)

The 3D volume files contain depth-interpolated data. Unlike the surface fields, the structure and dimensions vary depending on whether you are accessing the Global Daily files or the Regional High-Resolution (6-hourly) files.

**Common Coordinate Variables (All 3D Files):**
* `Depth` (m, positive down, Z-axis)
* `Latitude` (degrees_north)
* `Longitude` (degrees_east)
* `Date` (day as %Y%m%d.%f)

---

### 1. Global Daily Fields (`_daily_3z*.nc`)
Output every 24 hours, these files cover the global domain. To manage file size, individual variables are split into separate files.

**Dimensions:**
* `Y`: 3298 | `X`: 4500 (Global grid)
* `Depth`: 33 standard depth levels

| File Suffix | Variable | Standard Name | Units |
| :--- | :--- | :--- | :--- |
| `*_daily_3zsio.nc` | `salinity` | `sea_water_salinity` | psu |
| `*_daily_3ztio.nc` | `temperature` | `sea_water_potential_temperature` | degC |
| `*_daily_3zuio.nc` | `u` | `eastward_sea_water_velocity` | m/s |
| `*_daily_3zvio.nc` | `v` | `northward_sea_water_velocity` | m/s |

---

### 2. Regional High-Resolution Fields (`_6hrly_hvr_*.nc`)
Output every 6 hours, these files provide targeted coastal coverage. Unlike the global files, **all four 3D variables are combined into a single file**, and they feature a higher vertical resolution.

**Dimensions:**
* `Depth`: 40 high-resolution depth levels
* `Y` / `X`: Varies by region:
  * **Alaska:** Y = 850, X = 712
  * **US East:** Y = 1710, X = 742
  * **US West:** (Region-specific dimensions)

**Variables Contained in Each Regional File:**

| Variable | Standard Name | Units | Description |
| :--- | :--- | :--- | :--- |
| `u` | `eastward_sea_water_velocity` | m/s | 3D U-velocity (eastward) |
| `v` | `northward_sea_water_velocity` | m/s | 3D V-velocity (northward) |
| `temperature` | `sea_water_potential_temperature` | degC | 3D Potential temperature |
| `salinity` | `sea_water_salinity` | psu | 3D Salinity |

---
*Note: Just like the 2D surface files, 3D files are available as both forecasts (`f006` to `f192`) and nowcasts (`n006` to `n024`).*

---

### A Note on Nowcast Files (`n***`)
The 3D Nowcast/Hindcast files (e.g., `rtofs_glo_3dz_n024_daily_3zsio.nc` or `rtofs_glo_3dz_n006_6hrly_hvr_alaska.nc`) mirror the exact same structure, dimensions, and variables as their Forecast counterparts. 

* **Global Daily Nowcasts** maintain the 33 depth levels and split variables.
* **Regional High-Resolution Nowcasts** maintain the 40 depth levels and combined variables.
* **Time Coordinates:** Unlike the 2D `_ice.nc` anomaly, the internal `MT` and `Date` variables in **all** 3D nowcast files populate correctly, accurately reflecting the incremental valid time.
* To re-iterate on the `n-xx` convention, see below.
```
n-24 $\rightarrow$ Hour 00 ($24 - 24$)
n-23 $\rightarrow$ Hour 01 ($24 - 23$)
$\dots
$n-01 $\rightarrow$ Hour 23 ($24 - 1$)
```
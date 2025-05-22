# Spatial mean and standard deviation (not weighted by grid) for following regions

1. Global
2. Arctic
3. Antarctic
4. Eq. Pacific
5. Atlantic
6. Tropics and extratropics

We use the bathymetry to illustrate these regions

## Global 
![Untitled](https://github.com/user-attachments/assets/89fd250d-f4c5-45e8-9db4-104c34f2ed92)

## Arctic
![Untitled](https://github.com/user-attachments/assets/fee61056-0647-4a67-8dfe-91ce5d99ddf8)

## Antarctic
![Untitled](https://github.com/user-attachments/assets/b085e0a0-4642-4656-a68a-26b52277266d)

## Equatorial Pacific
![Untitled](https://github.com/user-attachments/assets/e25f82c7-8d00-41db-91d8-55f463b567e0)

## Atlantic
![Untitled](https://github.com/user-attachments/assets/fe349ca3-04a7-4bc2-a314-1a40f5e98f3d)

## Tropics and extratropics
![Untitled](https://github.com/user-attachments/assets/e0d4c2a3-2c51-4f00-9cd9-c6bea30f417b)

## East Pacific
![Untitled](https://github.com/user-attachments/assets/4104e8b0-fc2e-45af-a3a0-b3e987ad8e6a)

## Summary of all regions (in one figure). Look for intersection of lines.
![Untitled](https://github.com/user-attachments/assets/a196743f-b9c2-41b3-86cc-394ff90dfde5)

Above plots were creating using [this notebook](https://colab.research.google.com/drive/1OjY7yNSnK6lVY_KtGvdEDmocvH-rjoBL?usp=sharing); it is **not** world readable! 

## Illustration/example usage follows, [showing plots of SSH for the above mentioned `Tropics and extratropics`.](https://github.com/NOAA-EMC/RTOFS_GLO/pull/60#issuecomment-2898902024)

```
#!/bin/bash

base_dir="/u/santha.akella/tmp/plot_converted_nc/scripts/UFS_helpers/"
data_path_root="/lfs/h2/emc/ptmp/santha.akella/data/arch2nc/"

# -- SSH --
var_name="SSH"

# v2.4
sys_name="v2p4"
./get_dashboard_data.sh cac ${sys_name} ${data_path_root}/${sys_name} ${var_name} 2025-03-31 1 yes
mv ${base_dir}/scratch_${sys_name}/${var_name}/*.png ${base_dir}/scratch_${sys_name}/

./get_dashboard_data.sh cac ${sys_name} ${data_path_root}/${sys_name} ${var_name} 2025-04-09 1 yes
mv ${base_dir}/scratch_${sys_name}/${var_name}/*.png ${base_dir}/scratch_${sys_name}/

./get_dashboard_data.sh cac ${sys_name} ${data_path_root}/${sys_name} ${var_name} 2025-04-19 1 yes
mv ${base_dir}/scratch_${sys_name}/${var_name}/*.png ${base_dir}/scratch_${sys_name}/

./get_dashboard_data.sh cac ${sys_name} ${data_path_root}/${sys_name} ${var_name} 2025-04-23 1 yes
mv ${base_dir}/scratch_${sys_name}/${var_name}/*.png ${base_dir}/scratch_${sys_name}/
# --
```

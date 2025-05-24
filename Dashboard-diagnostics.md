# Spatial mean and standard deviation (not weighted by grid) for following regions

1. [Global](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Dashboard-diagnostics#global)
2. [Arctic](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Dashboard-diagnostics#arctic)
3. [Antarctic](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Dashboard-diagnostics#antarctic)
4. [Eq. Pacific](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Dashboard-diagnostics#equatorial-pacific)
5. [Atlantic](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Dashboard-diagnostics#atlantic)
6. [Tropics and extratropics](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Dashboard-diagnostics#tropics-and-extratropics)
7. [East Pacific](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Dashboard-diagnostics#east-pacific)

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
![Untitled](https://github.com/user-attachments/assets/f9fb0eda-b5fb-4177-947a-28b7a7d6d70a)

Above plots were creating using [this notebook](https://colab.research.google.com/drive/1OjY7yNSnK6lVY_KtGvdEDmocvH-rjoBL?usp=sharing); it is **not** world readable! 

## Illustration/example usage follows, [showing plots of SSH for the above mentioned `Tropics and extratropics`.](https://github.com/NOAA-EMC/RTOFS_GLO/pull/60#issuecomment-2898902024)

# Sequence of steps to create _dashboard_:

**Clone RTOFS**: `git clone git@github.com:NOAA-EMC/RTOFS_GLO.git`

`cd RTOFS_GLO/scripts/UFS_helpers`

Following steps are also listed at `scripts/UFS_helpers/README.md`:

1. Gather the data, if it is past `5-days`, one has to get that from the HPSS (tape/archive). Examples:
   - version **2.4**: 
   ```
   ./get_data_from_hpss.sh 2025-04-30 22 v2p4 /lfs/h2/emc/ptmp/santha.akella/data/rtofs rtofs_glo.t00z.n00.archs.
   ```

   - version **2.5** (parallel): 
   ```
   ./get_data_from_hpss.sh 2025-04-30 22 v2p5 /lfs/h2/emc/ptmp/santha.akella/data/rtofs rtofs_glo.t00z.n00.archs.
   ```

2. Convert format (archive to netcdf).
2.a Edit `config_archive_to_nc.yaml`
2.b Load python modules (manually)!
    ```
    module use /apps/dev/modulefiles/
    ml ve/evs/2.0_py312
    ```
    Recommend checking (manually) that the modules have been loaded.
2.c Convert: `./convert_2d_archive_2nc.py --config_file ./config_archive_to_nc.yaml`

3. Gather statistics, also save plots of `SSH` on `May 20, 2025` for the above shown regions:

    ```
    #!/bin/bash

    base_dir="/u/santha.akella/tmp/plot_converted_nc/scripts/UFS_helpers/"
    data_path_root="/lfs/h2/emc/ptmp/santha.akella/data/arch2nc/"

    var_name="SSH"
    sys_name="v2p4"

    ./get_dashboard_data.sh cac ${sys_name} ${data_path_root}/${sys_name} ${var_name} 2025-05-19 1 yes
    mv ${base_dir}/scratch_${sys_name}/${var_name}/*.png ${base_dir}/scratch_${sys_name}/
    ```

    **Note**: 
    - (Of course) It is much **faster** if plots are **not** saved! 
    - Statistics (mean and standard deviation) are saved to ASCII files.
    - Find output(plots and statistics) in `${base_dir}/scratch_${sys_name}/${var_name}/` or what ever was set (above).

    Following figures show the saved plots.

![SSH_Global_2025-05-20T00](https://github.com/user-attachments/assets/9c1c76e7-9138-4866-8220-bb4a374b2992)
![SSH_Trop_2025-05-20T00](https://github.com/user-attachments/assets/a45efd4e-c2c9-4e17-b966-e9737b986839)
![SSH_Eq_Pac_2025-05-20T00](https://github.com/user-attachments/assets/d8213911-d579-46d4-933d-a6a066d76fd2)
![SSH_Antarctic_2025-05-20T00](https://github.com/user-attachments/assets/53973137-dd6a-4876-8c92-ad45144bbe09)
![SSH_Arctic_2025-05-20T00](https://github.com/user-attachments/assets/576ce34c-830d-4b83-b119-140237ae0671)
![SSH_Atlantic_2025-05-20T00](https://github.com/user-attachments/assets/38e136f0-5292-4f5c-b544-f24ddc56b7b1)
![SSH_e_Pac_2025-05-20T00](https://github.com/user-attachments/assets/236d9e4e-97fb-4eeb-a695-2025c542e8cb)

4. Create dashboard plots:

4.a Edit configuration (as needed), set via: `config_dashboard.yaml`

4.b `./plot_dashboard.py`

![Global_SSH_summary](https://github.com/user-attachments/assets/f156b417-c254-451c-8a7c-91ad1daf3f3c)
![Trop_SSH_summary](https://github.com/user-attachments/assets/610203a8-ec44-44f0-9efe-2dcd071744d9)
![Eq_Pac_SSH_summary](https://github.com/user-attachments/assets/3d06f704-ebd6-4cd9-adf0-8da1ab3b9f05)
![Antarctic_SSH_summary](https://github.com/user-attachments/assets/3477902d-f679-4dbc-a344-978fe71344d0)
![Arctic_SSH_summary](https://github.com/user-attachments/assets/3bf5dcb9-2a4e-43aa-8e84-0ed8e0fe3ac7)
![Atlantic_SSH_summary](https://github.com/user-attachments/assets/cda581e2-1d2b-4f12-b025-74ebb74acc37)
![e_Pac_SSH_summary](https://github.com/user-attachments/assets/5e0845c3-2ea2-40da-bd5d-20aa506dc6df)


All done!

## To- do (next steps):
1. Clean up [this figure](https://github.com/NOAA-EMC/RTOFS_GLO/wiki/Dashboard-diagnostics#summary-of-all-regions-in-one-figure-look-for-intersection-of-lines)- to show the regions **clearly**.
2. Statistics (mean and standard deviation) should be weighted by the grid area- easier with MOM6!
3. Extend to include 3-d fields, beyond the 2-d fields (SSH, SST, SSS, Currents).

# Clone

`git clone git@github.com:NOAA-EMC/FRE-NCtools.git`

# Build

- Broadly follow these [instructions](https://github.com/NOAA-EMC/FRE-NCtools?tab=readme-ov-file#building-and-installation---common-options)

- Type following (on screen) so these are loaded into the current env

```
module purge
module load PrgEnv-intel/8.1.0
module load intel/19.1.3.304
module load craype/2.7.17
module load python/3.12.0
module load hdf5/1.10.6
module load netcdf/4.7.4
module load nco/5.2.4
module load cmake/3.20.2

module list

export MPICH_UNEX_BUFFER_SIZE=256m
export MPICH_MAX_SHORT_MSG_SIZE=64000
export MPICH_PTL_UNEX_EVENTS=160k
export KMP_STACKSIZE=2g
export F_UFMTENDIAN=big
export NC_BLKSZ=64K
export CRAY_CPU_TARGET=x86-64

# Set Environment Variables for Cray Wrappers
export CC=gcc
export FC=ftn
export CXX=CC

# Keep your existing flags and add -std=gnu99
export CFLAGS="-O2 -std=gnu99"

# Fortran flags can stay as they were (no change needed here)
export FCFLAGS="-O2 -qopenmp"

```
and then:

```
cd FRE-NCtools

# Remove the static keyword from specific variables to keep c-compiler happy.
# Turn them into "automatic" variables, which are allowed to be initialized with runtime values.
# Patch the source code to remove 'static' from the problematic matrix variables

sed -i 's/static const double m/const double m/g' lib/libfrencutils/mosaic_util.c
```

```
autoreconf -i
mkdir build && cd build

../configure --prefix=/lfs/h2/emc/couple/noscrub/santha.akella/fre-nctools_15Jan2026 |& tee config.log

make -j 4 |& tee make.log
make install
```

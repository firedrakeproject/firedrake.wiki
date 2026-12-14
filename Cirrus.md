[Cirrus documentation](https://docs.cirrus.ac.uk/)

This build process is valid as of October 2026

This slurm job will install PETSc into a subdirectory (named `firedrake-dev`) of the location you submit the job from. This should be an appropriate directory underneath `/epccfs` depending on your project and username.

If you want to use complex mode or 64-bit integers you'll need to change the appropriate compiler flags here.

```
#!/bin/bash --login
#SBATCH --job-name=petsc_install
#SBATCH --partition=standard
#SBATCH --qos=standard
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --hint=nomultithread
#SBATCH --time=01:30:00
#SBATCH --output=petsc_install-%j.log

set -euo pipefail

INSTALL_DIR="$(realpath -m "${INSTALL_DIR:-$SLURM_SUBMIT_DIR/firedrake-dev}")"

module restore
module load PrgEnv-gnu
module load cray-mpich cray-libsci cray-fftw cray-hdf5-parallel
module load cray-netcdf-hdf5parallel cray-python cmake
module list

export CRAYPE_LINK_TYPE=dynamic
export LD_LIBRARY_PATH="$CRAY_LD_LIBRARY_PATH${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export OMP_NUM_THREADS=1
export PETSC_DIR="$INSTALL_DIR/petsc"
export PETSC_ARCH=arch-firedrake-cirrus

if [[ ! -d "$PETSC_DIR/.git" ]]; then
    git clone https://gitlab.com/petsc/petsc.git "$PETSC_DIR"
fi

cd "$PETSC_DIR"
./configure \
    --with-cc=cc --with-cxx=CC --with-fc=ftn \
    --with-mpiexec='srun --cpus-per-task=1' \
    --with-make-np="$SLURM_CPUS_PER_TASK" \
    --with-c2html=0 --with-debugging=0 --with-fortran-bindings=0 \
    --with-shared-libraries=1 --with-strict-petscerrorcode \
    --COPTFLAGS='-O3' --CXXOPTFLAGS='-O3' \
    --FOPTFLAGS='-O3' --FFLAGS='-fallow-argument-mismatch' \
    --with-blaslapack=1 --with-scalapack=1 \
    --with-fftw-dir="$FFTW_ROOT" \
    --with-hdf5-dir="$CRAY_HDF5_PARALLEL_PREFIX" \
    --with-netcdf-dir="$CRAY_NETCDF_HDF5PARALLEL_PREFIX" \
    --with-zlib=1 \
    --download-hwloc \
    --download-bison --download-ptscotch --download-suitesparse \
    --download-superlu_dist --download-mumps --download-hypre \
    --download-pnetcdf --download-metis

make -j"$SLURM_CPUS_PER_TASK" all
MPIEXEC_TAIL='--quiet --slurmd-debug=quiet' make check
```

You should then clone the firedrake repository into `firedrake-dev` and checkout the branch you need.

The slurm job below will install firedrake into a venv using the PETSc install from above. Run this from the same directory you ran the above job

```
#!/bin/bash --login
#SBATCH --job-name=firedrake_install
#SBATCH --partition=standard
#SBATCH --qos=standard
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --hint=nomultithread
#SBATCH --time=01:30:00
#SBATCH --output=firedrake_install-%j.log

set -euo pipefail

INSTALL_DIR="$(realpath -m "${INSTALL_DIR:-$SLURM_SUBMIT_DIR/firedrake-dev}")"
if [[ ! -d "$INSTALL_DIR/firedrake" ]]; then
    echo "ERROR: Firedrake source directory is missing: $INSTALL_DIR/firedrake" >&2
    exit 1
fi

module restore
module load PrgEnv-gnu
module load cray-mpich cray-libsci cray-fftw cray-hdf5-parallel
module load cray-netcdf-hdf5parallel cray-python cmake
module list

export CRAYPE_LINK_TYPE=dynamic
export LD_LIBRARY_PATH="$CRAY_MPICH_DIR/lib-abi-mpich:$CRAY_LD_LIBRARY_PATH${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export CC=cc CXX=CC FC=ftn MPICC=cc
export FFLAGS='-O3 -fPIC -fallow-argument-mismatch'
export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1
export TMPDIR="$INSTALL_DIR/tmp"
export XDG_CACHE_HOME="$INSTALL_DIR/cache"
export MPLCONFIGDIR="$XDG_CACHE_HOME/matplotlib"
mkdir -p "$TMPDIR" "$XDG_CACHE_HOME" "$MPLCONFIGDIR"

export HDF5_DIR="$CRAY_HDF5_PARALLEL_PREFIX"
export HDF5_MPI=ON
export PETSC_DIR="$INSTALL_DIR/petsc"
export PETSC_ARCH=arch-firedrake-cirrus
export LD_LIBRARY_PATH="$PETSC_DIR/$PETSC_ARCH/lib:$LD_LIBRARY_PATH"

python3 -m venv --system-site-packages "$INSTALL_DIR/venv-firedrake"
source "$INSTALL_DIR/venv-firedrake/bin/activate"

cd "$INSTALL_DIR"
python3 -m pip install --upgrade --only-binary=numpy,scipy 'numpy>=2.1,<3' 'scipy>=1.14'
python3 -m pip install --no-cache-dir --no-binary=mpi4py 'mpi4py==4.1.1'
python3 -m pip install -r "$INSTALL_DIR/firedrake/requirements-build.txt"
python3 -m pip install --no-build-isolation "$PETSC_DIR/src/binding/petsc4py"
python3 -m pip install --no-cache-dir --no-build-isolation --no-binary=h5py \
    --no-deps --ignore-installed 'h5py>3.12.1'
python3 -m pip install --no-build-isolation --no-binary=mpi4py,h5py \
    'mpi4py==4.1.1' --editable "$INSTALL_DIR/firedrake[check]"

cat > "$INSTALL_DIR/activate-firedrake.sh" <<EOF
#!/bin/bash
module restore
module load ${LOADEDMODULES//:/ }
export CRAYPE_LINK_TYPE=dynamic
export CC=cc CXX=CC FC=ftn MPICC=cc
export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1
export PETSC_DIR="$PETSC_DIR" PETSC_ARCH="$PETSC_ARCH"
export LD_LIBRARY_PATH="\$PETSC_DIR/\$PETSC_ARCH/lib:\$CRAY_MPICH_DIR/lib-abi-mpich:\$CRAY_LD_LIBRARY_PATH\${LD_LIBRARY_PATH:+:\$LD_LIBRARY_PATH}"
export TMPDIR="$TMPDIR" XDG_CACHE_HOME="$XDG_CACHE_HOME"
export MPLCONFIGDIR="$MPLCONFIGDIR"
mkdir -p "\$MPLCONFIGDIR"
source "$INSTALL_DIR/venv-firedrake/bin/activate"
EOF

firedrake-check --mpiexec 'srun --cpus-per-task=1 -n'
```

This will also create a file `activate-firedrake.sh` inside `firedrake-dev` which you can `source` to load the appropriate modules and activate the virtual environment.
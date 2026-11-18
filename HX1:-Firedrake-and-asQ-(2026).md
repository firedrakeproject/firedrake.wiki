> **Note:** This installation was tested on HX1 in November 2026.
> Newer versions of Firedrake or asQ may require changes.

```
#!/bin/bash
#PBS -N firedrake_install
#PBS -l select=1:ncpus=16:mem=64gb:mpiprocs=16
#PBS -l walltime=03:00:00
#PBS -j oe
#PBS -o firedrake_install.log

set -euo pipefail

# ============================================================
# Configuration
# ============================================================

INSTALL_DIR="$HOME/firedrake-dev"
NPROCS=16

FIREDRAKE_VERSION="2026.4.1"
PETSC_VERSION="v3.25.0"
ASQ_VERSION="2026.2"

export OMP_NUM_THREADS=1

mkdir -p "$INSTALL_DIR/logs"

LOGFILE="$INSTALL_DIR/logs/install_foss_$(date +%Y%m%d_%H%M%S).log"
exec > >(tee -a "$LOGFILE") 2>&1

echo "Installation started: $(date -Iseconds)"

# ============================================================
# Load modules
# ============================================================

echo ""
echo "Loading modules"

module purge
module load buildenv/default-foss-2025b
module load CMake/4.0.3-GCCcore-14.3.0
module load HDF5/1.14.6-gompi-2025b
module load Python/3.13.5-GCCcore-14.3.0

module list

# ============================================================
# Clone PETSc
# ============================================================

echo ""
echo "Cloning PETSc $PETSC_VERSION"

git clone --depth 1 --single-branch --branch "$PETSC_VERSION" \
    https://gitlab.com/petsc/petsc.git \
    "$INSTALL_DIR/petsc"

export PETSC_DIR="$INSTALL_DIR/petsc"
export PETSC_ARCH=arch-firedrake-default

cd "$PETSC_DIR"

# ============================================================
# Configure PETSc
# ============================================================

echo ""
echo "Configuring PETSc"

./configure \
    --with-cc=mpicc \
    --with-cxx=mpicxx \
    --with-fc=mpif90 \
    --with-c2html=0 \
    --with-debugging=0 \
    --with-fortran-bindings=0 \
    --with-shared-libraries=1 \
    --with-strict-petscerrorcode \
    PETSC_ARCH="$PETSC_ARCH" \
    --COPTFLAGS='-O3 -march=native -mtune=native' \
    --CXXOPTFLAGS='-O3 -march=native -mtune=native' \
    --FOPTFLAGS='-O3 -march=native -mtune=native' \
    --with-blaslapack-dir="$EBROOTFLEXIBLAS" \
    --with-scalapack-dir="$EBROOTSCALAPACK" \
    --with-fftw-dir="$EBROOTFFTW" \
    --with-hwloc-dir="$EBROOTHWLOC" \
    --with-zlib-dir="$EBROOTZLIB" \
    --with-hdf5-dir="$EBROOTHDF5" \
    --download-bison \
    --download-ptscotch \
    --download-suitesparse \
    --download-superlu_dist \
    --download-mumps \
    --download-hypre \
    --download-pnetcdf \
    --download-netcdf \
    --download-metis \
    --download-ctetgen

# ============================================================
# Build PETSc
# ============================================================

echo ""
echo "Building PETSc"

make -j"$NPROCS" \
    PETSC_DIR="$PETSC_DIR" \
    PETSC_ARCH="$PETSC_ARCH" all

# ============================================================
# Check PETSc
# ============================================================

echo ""
echo "Running PETSc check"

PETSC_CHECK_LOG="$INSTALL_DIR/logs/petsc_check_$(date +%Y%m%d_%H%M%S).log"

if ! make PETSC_DIR="$PETSC_DIR" \
    PETSC_ARCH="$PETSC_ARCH" check \
    2>&1 | tee "$PETSC_CHECK_LOG"; then

    echo "ERROR: PETSc check failed."
    exit 1
fi

echo "PETSc checks passed."

# ============================================================
# Clone Firedrake
# ============================================================

echo ""
echo "Cloning Firedrake $FIREDRAKE_VERSION"

git clone --branch "$FIREDRAKE_VERSION" \
    https://github.com/firedrakeproject/firedrake.git \
    "$INSTALL_DIR/firedrake"

# ============================================================
# Set environment
# ============================================================

export CC=mpicc
export CXX=mpicxx
export HDF5_MPI=ON
export HDF5_DIR="$EBROOTHDF5"

# ============================================================
# Create Python virtual environment
# ============================================================

echo ""
echo "Creating virtual environment"

cd "$INSTALL_DIR"

python3 -m venv venv-firedrake

source "$INSTALL_DIR/venv-firedrake/bin/activate"

echo "Python: $(which python)"
python --version

python -m pip install --upgrade pip

# ============================================================
# Install petsc4py
# ============================================================

echo ""
echo "Installing petsc4py"

python -m pip install \
    "$PETSC_DIR/src/binding/petsc4py"

# ============================================================
# Install Firedrake
# ============================================================

echo ""
echo "Installing Firedrake build requirements"

python -m pip install \
    -r "$INSTALL_DIR/firedrake/requirements-build.txt"

echo ""
echo "Installing Firedrake"

python -m pip install \
    --no-build-isolation \
    --no-binary h5py \
    --editable "$INSTALL_DIR/firedrake[check]"

# ============================================================
# Check Firedrake
# ============================================================

echo ""
echo "Running firedrake-check"

CHECK_LOG="$INSTALL_DIR/logs/firedrake_check_$(date +%Y%m%d_%H%M%S).log"

if ! firedrake-check 2>&1 | tee "$CHECK_LOG"; then
    echo "WARNING: firedrake-check reported failures."
    echo "See $CHECK_LOG"
fi

# ============================================================
# Clone and install asQ
# ============================================================

echo ""
echo "Cloning asQ $ASQ_VERSION"

git clone --branch "$ASQ_VERSION" \
    https://github.com/firedrakeproject/asQ.git \
    "$INSTALL_DIR/asQ"

echo ""
echo "Installing asQ"

python -m pip install \
    --no-build-isolation \
    --editable "$INSTALL_DIR/asQ"

# ============================================================
# Verify installation
# ============================================================

echo ""
echo "Verifying Firedrake and asQ"

python -c "import firedrake; print('Firedrake import OK')"
python -c "import asQ; print('asQ import OK')"

python -m pip show firedrake

echo ""
echo "Firedrake commit:"
git -C "$INSTALL_DIR/firedrake" log -1 --oneline

echo ""
echo "PETSc commit:"
git -C "$INSTALL_DIR/petsc" log -1 --oneline

echo ""
echo "asQ commit:"
git -C "$INSTALL_DIR/asQ" log -1 --oneline

echo ""
echo "Installation complete: $(date -Iseconds)"
echo ""
echo "To use Firedrake + asQ in future sessions:"
echo "  module purge"
echo "  module load buildenv/default-foss-2025b"
echo "  module load CMake/4.0.3-GCCcore-14.3.0"
echo "  module load HDF5/1.14.6-gompi-2025b"
echo "  module load Python/3.13.5-GCCcore-14.3.0"
echo "  export PETSC_DIR=$INSTALL_DIR/petsc"
echo "  export PETSC_ARCH=arch-firedrake-default"
echo "  export OMP_NUM_THREADS=1"
echo "  source $INSTALL_DIR/venv-firedrake/bin/activate"
```
In order to make 3d visualization of SpECTRE data one must use VisIt or ParaView. Some support for the yt-project exists, though they are not yet able to handle general unstructured hexahedron or higher-order hexahedral elements.

The ParaView and OSMesa instructions are based on the ParaView documentation
[here](https://www.paraview.org/Wiki/ParaView/ParaView_And_Mesa_3D).

## Building OSMesa

[OSMesa](https://www.mesa3d.org/osmesa.html) (off-screen Mesa) is used by both ParaView and VisIt for off-screen rendering, which is the standard for visualizing large data sets on HPC systems. Unfortunately installing OSMesa can be tricky. These instructions allow installation of OSMesa on the Wheeler supercomputer located at Caltech. First OSMesa 17.3.3 must be downloaded using:
```
wget ftp://ftp.freedesktop.org/pub/mesa/mesa-17.3.3.tar.gz
```
To build OSMesa use:
```
module purge && module load gcc/5.3.0

./configure \
  --prefix=/usr/local/osmesa/17.3.3 \
  --enable-opengl --disable-gles1 --disable-gles2 \
  --disable-va --disable-xvmc --disable-vdpau \
  --enable-shared-glapi --disable-texture-float \
  --enable-llvm --disable-llvm-shared-libs --with-gallium-drivers=swrast,swr \
  --disable-dri --with-dri-drivers= --disable-egl --with-egl-platforms= \
  --disable-gbm --disable-glx \
  --disable-osmesa --enable-gallium-osmesa \
  --with-llvm-prefix=/usr/local/llvm/5.0.1/
```
The installation prefix `--prefix` must be changed according to where you would like OSMesa to be installed. The LLVM prefix is necessary to tell OSMesa where to locate the LLVM libraries. Do not load the corresponding LLVM module.

Once configuration is complete run:
```
make -j10
```
and if OSMesa builds successfully run
```
make install
```
to install into the `prefix` directory.

## Building ParaView

[ParaView](https://www.paraview.org/) only depends on OSMesa,
by default it will compile the correct
VTK library itself. This guide is based on the ParaView guides
found
[here](https://www.paraview.org/Wiki/ParaView/ParaView_And_Mesa_3D)
and [here](https://www.paraview.org/Wiki/ParaView:Build_And_Install).
First clone and checkout the version of ParaView you wish to build.
For example, if you wish to build version `5.6.0` then run:
```
git clone https://gitlab.kitware.com/paraview/paraview.git
cd paraview && git checkout v5.6.0
git submodule update --init --recursive
```
To build ParaView for offscreen rendering you'll need the modules:
```
module purge && module load gcc/5.3.0 hdf5/1.8.17 cmake/3.9.4 openmpi/2.0.1
```
To build, run:
```
mkdir build && cd ./build
cmake -D CMAKE_INSTALL_PREFIX=/usr/local/paraview/5.6.0 \
  -D CMAKE_BUILD_TYPE=Release \
  -D CMAKE_C_COMPILER=gcc -D CMAKE_CXX_COMPILER=g++ \
  -D PARAVIEW_BUILD_QT_GUI=OFF -D VTK_USE_X=OFF \
  -D OPENGL_INCLUDE_DIR=IGNORE \
  -D OPENGL_gl_LIBRARY=IGNORE \
  -D OSMESA_INCLUDE_DIR=/usr/local/osmesa/17.3.3/include \
  -D OSMESA_LIBRARY=/home/usr/local/osmesa/17.3.3/lib/libOSMesa.so \
  -D VTK_OPENGL_HAS_OSMESA=ON -D VTK_DEFAULT_RENDER_WINDOW_OFFSCREEN=ON \
  -D BUILD_SHARED_LIBS=ON -D BUILD_TESTING=OFF \
  -D PARAVIEW_USE_MPI=ON -D PARAVIEW_ENABLE_PYTHON=ON \
  -D CMAKE_INSTALL_RPATH=/usr/local/gcc/5.3.0/lib64:/usr/local/osmesa/17.3.3/lib:/usr/local/HDF5/1.8.17/lib:/usr/local/OpenMPI/2.0.1/lib/openmpi:/usr/local/OpenMPI/2.0.1/lib \
  ..
make -j10
```
Note that you must update the `CMAKE_INSTALL_PREFIX`, the `OSMESA_INCLUDE_DIR`,
the `OSMESA_LIBRARY`, and the `CMAKE_INSTALL_RPATH` to point to the correct paths.
The variable `CMAKE_INSTALL_RPATH` is set so that you do not need to load all 
the dependencies explicitly but can later just load the `paraview/5.6.0` module.
If everything compiled successfully then run:
```
make install -j10
```

#### Threading with OpenMP

You can enabling threading in addition to OpenMP by setting the CMake flag
```
VTK_SMP_IMPLEMENTATION_TYPE=OpenMP
```
The number of threads is controlled in the usual manner with the environment
variable `OMP_NUM_THREADS`. Threading in VTK filters has been available since
VTK version 6.1. Threading has the advantage that memory is shared between
different threads, thus reducing the overall memory footprint and the amount
of communication necessary through the MPI layer.

### Using ParaView remotely

ParaView supports remote visualization where the actual rendering and heavy lifting
is done on one or more compute nodes on a large HPC system. This avoids having to copy
data to a local machine, which might not even be possible for large data sets.

```
ssh -L11111:wheeler:11111 wheeler
```

## Building VisIt

### Building VTK
[VTK]() is the backend which does a lot of the rendering work for ParaView and VisIt.
As of this writing VisIt 2.13.3 is the latest stable version and requires VTK version
6.1.0 which can be downloaded from
[GitHub](https://github.com/Kitware/VTK/archive/v6.1.0.tar.gz). To build VTK run:
```
wget https://github.com/Kitware/VTK/archive/v6.1.0.tar.gz
```
followed by
```
tar xzf v6.1.0.tar.gz && cd VTK-6.1.0 && mkdir build && cd build
```
The only module loaded on Wheeler should be `gcc/5.3.0`:
```
module purge && module load gcc/5.3.0
```
Finally, the CMake command is:
```
cmake -D CMAKE_INSTALL_PREFIX=/home/nils/visit/install \
  -D CMAKE_BUILD_TYPE=Release \
  -D CMAKE_C_COMPILER=gcc -D CMAKE_CXX_COMPILER=g++ \
  -D VTK_USE_X=OFF \
  -D OSMESA_INCLUDE_DIR=/home/nils/visit/install/include \
  -D OSMESA_LIBRARY=/home/nils/visit/install/lib/libOSMesa.so \
  -D VTK_OPENGL_HAS_OSMESA=ON ..
```
Note that you must adjust the `CMAKE_INSTALL_PREFIX`, `OSMESA_INCLUDE_DIR`, and
`OSMESA_LIBRARY` for your setup. To build VTK run
```
make -j10
```
If everything built correctly run
```
make install
```
to install the VTK libraries into the `CMAKE_INSTALL_PREFIX` directory.

### Building VisIt

Info: https://www.visitusers.org/index.php?title=VisIt_CMake_Build_System

```
wget http://portal.nersc.gov/project/visit/releases/2.13.3/visit2.13.3.tar.gz
```

```
cmake -D CMAKE_INSTALL_PREFIX=/home/nils/visit/install \
  -D CMAKE_BUILD_TYPE=Release \
  -D CMAKE_C_COMPILER=gcc -D CMAKE_CXX_COMPILER=g++ \
  -D VISIT_PARALLEL=ON -D VISIT_PYTHON_SCRIPTING=ON \
  -D VISIT_MPI_COMPILER=/usr/local/OpenMPI/2.0.1/bin/mpicxx \
  -D VISIT_SERVER_COMPONENTS_ONLY=ON -D VISIT_VTK_DIR=/home/nils/visit/install \
  -D VISIT_HDF5_DIR=/usr/local/HDF5/1.8.17/ \
  -D VISIT_MESA_DIR=/home/nils/visit/install \
  -D VISIT_USE_X=OFF \
  -D VISIT_XDMF_DIR=/home/nils/visit/install \
  -D VISIT_BOOST_DIR=/usr/local/boost/1.65.0-gcc-6.4.0/ \
  -D VISIT_PYTHON_DIR=/home/nils/anaconda-3.6.3 ../src
```

Without an update to ParaView to support the officially released XDMF2 library we need to check out commit `458d0e0d9b9f185be90dc578c7a69e7736b1d631` (I think, need to test).

Need to figure out how to configure 3rd party libs.






```
Currently Loaded Modulefiles:
  1) gcc/5.3.0                3) cmake/3.9.4              5) openmpi/2.0.1
  2) hdf5/1.8.17              4) python/anaconda2-4.1.1   6) paraview/5.6.0
```
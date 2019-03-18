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
  --prefix=/home/nils/visit/install \
  --enable-opengl --disable-gles1 --disable-gles2 \
  --disable-va --disable-xvmc --disable-vdpau \
  --enable-shared-glapi --disable-texture-float \
  --enable-llvm --disable-llvm-shared-libs --with-gallium-drivers=swrast,swr \
  --disable-dri --with-dri-drivers= --disable-egl --with-egl-platforms= \
  --disable-gbm --disable-glx \
  --disable-osmesa --enable-gallium-osmesa \
  --with-llvm-prefix=/usr/local/llvm/5.0.1/
```
The installation prefix `--prefix` must be changed according to where you would like OSMesa to be installed. The LLVM prefix is necessary to tell OSMesa where to locate the LLVM libraries. Do not not the corresponding LLVM module.

Once configuration is complete run:
```
make -j10
```
and if OSMesa builds successfully run
```
make install
```
to install into the `prefix` directory.

## Building VTK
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
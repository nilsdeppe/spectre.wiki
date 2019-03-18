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
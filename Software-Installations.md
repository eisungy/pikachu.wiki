# gcc-8.2.0

**Installed prerequisites that did not exist or was not compatible in pikachu**
* mpc
* isl

Note that the path to installed `isl` should be included in `LD_LIBRARY_PATH`

### Configure
> [root@pikachu gccbuild]# ../gcc-8.2.0/configure --prefix=/opt/gcc/gcc-8.2.0 --with-mpc=/opt/mpc-1.1.0-gcc4.8.5  --enable-bootstrap --enable-shared --enable-threads=posix --enable-checking=release --with-system-zlib --enable-__cxa_atexit --disable-libunwind-exceptions --enable-gnu-unique-object --enable-linker-build-id --with-linker-hash-style=gnu --enable-languages=c,c++,objc,obj-c++,fortran --enable-plugin --enable-initfini-array --disable-libgcj --with-isl=/opt/isl-0.18-gcc4.8.5 --with-cloog=/builddir/build/BUILD/gcc-4.8.5-20150702/obj-x86_64-redhat-linux/cloog-install --enable-gnu-indirect-function --with-tune=generic --with-arch_32=x86-64 --build=x86_64-redhat-linux --disable-multilib

It referred to originally installed gcc configuration by `gcc -v`. But there were following modifications

* `--with-isl`: originally installed isl wasn't seem to be compatible, which yielded an error. So `isl` was newly installed and its path should be an input for this option.

* `--disable-multilib`
This option was recommended by an error.
> configure: error: I suspect your system does not have 32-bit development libraries (libc and headers). If you have them, rerun configure with --enable-multilib. If you do not have them, and want to build a 64-bit-only compiler, rerun configure with --disable-multilib


## make
Parallel make is feasible. So use `-j` for fast compiling.

# htop-2.2.0

This is just a utility advanced from `top` command

# PETSC ported by INTEL compilers

PETSC library installs SOWING library which requires `gcc`. Therefore, `gcc` module in addition to `intel` should be loaded. Also, some programs to install automatically requires `cmake`. In our cluster, `cmake` is under `gcc`. Thus, the loaded modules should be as below.

```
Currently Loaded Modulefiles:
  1) intel/2019_u4   2) mpich/3.3       3) gcc/8.2.0       4) cmake/3.14.2
```

GENE requires complex version of PETSC. Configure for complex version of PETSC is as follows.

> ./configure CC=mpicc F90=mpif90 FC=mpif90 CXX=mpicxx --prefix=/opt/petsc-3.10.4-mpich-3.3-intel-2019_u4-complex --with-blaslapack-dir=/opt/intel/2019_u4/mkl --download-chombo=yes --download-metis=yes --download-parmetis=yes --download-superlu=yes --download-superlu_dist=yes --download-triangle=yes --download-hdf5=yes --with-cxx-dialect=C++11 --with-scalar-type=complex --download-slepc=yes --download-scalapack=yes

Note that `hypre` installation does not work with complex version of PETSC.

#MFEM

```
Currently Loaded Modulefiles:
  1) gcc/8.2.0      2) mpich/3.3      3) metis/5.1.0    4) hypre/2.17.0   5) cmake/3.14.2
```

> make parallel -j MFEM_USE_METIS_5=YES METIS_DIR=$METIS_HOME HYPRE_DIR=$HYPRE_HOME MFEM_USE_PUMI=YES PUMI_DIR=/home/esyoon/openlib/core-gcc-8.2.0-mpich-3.3 
> make install PREFIX=/home/esyoon/openlib/mfem-4.0-rc2-mpich-3.3-gcc.8.2.0


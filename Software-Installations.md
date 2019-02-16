## gcc-8.2.0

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
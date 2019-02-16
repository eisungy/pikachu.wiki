## gcc-8.2.0

```
../gcc-8.2.0/configure --prefix=/opt/gcc/gcc-8.2.0
```

Error message
```
checking for the correct version of gmp.h... yes
checking for the correct version of mpfr.h... yes
checking for the correct version of mpc.h... no
configure: error: Building GCC requires GMP 4.2+, MPFR 2.4.0+ and MPC 0.8.0+.
Try the --with-gmp, --with-mpfr and/or --with-mpc options to specify
their locations.  Source code for these libraries can be found at
their respective hosting sites as well as at
ftp://gcc.gnu.org/pub/gcc/infrastructure/.  See also
http://gcc.gnu.org/install/prerequisites.html for additional info.  If
you obtained GMP, MPFR and/or MPC from a vendor distribution package,
make sure that you have installed both the libraries and the header
files.  They may be located in separate packages.
```

mpc wasn't installed. It is installed to
```
/opt/mpc-1.1.0-gcc4.8.5
```
An installation message
```
----------------------------------------------------------------------
Libraries have been installed in:
   /opt/mpc-1.1.0-gcc4.8.5/lib

If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the '-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the 'LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the 'LD_RUN_PATH' environment variable
     during linking
   - use the '-Wl,-rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to '/etc/ld.so.conf
```

During gcc configure
```
configure: error: I suspect your system does not have 32-bit development libraries (libc and headers). If you have them, rerun configure with --enable-multilib. If you do not have them, and want to build a 64-bit-only compiler, rerun configure with --disable-multilib
```

Below worked. It referred to originally installed gcc configuration by `gcc -v`. Then, due to the above error message, I put `--disable-multilib`, which results in the clean configure.

```
[root@pikachu gccbuild]# ../gcc-8.2.0/configure --prefix=/opt/gcc/gcc-8.2.0 --with-mpc=/opt/mpc-1.1.0-gcc4.8.5  --enable-bootstrap --enable-shared --enable-threads=posix --enable-checking=release --with-system-zlib --enable-__cxa_atexit --disable-libunwind-exceptions --enable-gnu-unique-object --enable-linker-build-id --with-linker-hash-style=gnu --enable-languages=c,c++,objc,obj-c++,fortran --enable-plugin --enable-initfini-array --disable-libgcj --with-isl=/opt/isl-0.18-gcc4.8.5 --with-cloog=/builddir/build/BUILD/gcc-4.8.5-20150702/obj-x86_64-redhat-linux/cloog-install --enable-gnu-indirect-function --with-tune=generic --with-arch_32=x86-64 --build=x86_64-redhat-linux --disable-multilib
```

Compiling ends up with an error.
```
/root/gccbuild/./gcc/xgcc -B/root/gccbuild/./gcc/ -xc -nostdinc /dev/null -S -o /dev/null -fself-test=../../gcc-8.2.0/gcc/testsuite/selftests
/root/gccbuild/./gcc/cc1: error while loading shared libraries: libisl.so.15: cannot open shared object file: No such file or directory
```
sol) Installed `isl` directory is put to `LD_LIBRARY_PATH`
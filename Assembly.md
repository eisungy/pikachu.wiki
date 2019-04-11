
# Compile to get Assembly code from high level language

Note that if you use `Cygwin` to get linux environment in Windows, you might not be able to run the program even though you can get an executable. Syscall like `0x80` in linux does not work for windows, and Cygwin cannot perfectly mimic linux up to the syscall.

## Web Simulator

* [https://gcc.godbolt.org/](https://gcc.godbolt.org/)
    * [How this works](https://xania.org/201609/how-compiler-explorer-runs-on-amazon)
    * You can test not only OpenMP but also OpenACC using compiler flags

## GFortran / GCC
* `-S`
    * Below command creates hello.s with OMP
     ```shell 
     gfortran -S hello.F90 -fopenmp
     ```


[seh_* instruction](https://stackoverflow.com/questions/20819927/what-are-seh-assembly-commands-that-gcc-outputs)

# X86_64

* [Cheatsheet from Brown univ](https://cs.brown.edu/courses/cs033/docs/guides/x64_cheatsheet.pdf)
* [CMU](https://www.cs.cmu.edu/~fp/courses/15213-s07/misc/asm64-handout.pdf)
* [Intro to 64 asm - INTEL](https://software.intel.com/en-us/articles/introduction-to-x64-assembly)
* [Intel® 64 and IA-32 Architectures Developer's Manual](https://www.intel.com/content/www/us/en/architecture-and-technology/64-ia-32-architectures-software-developer-manual-325462.html)
* [Intel instruction set references](https://www.intel.com/content/dam/www/public/us/en/documents/manuals/64-ia-32-architectures-software-developer-instruction-set-reference-manual-325383.pdf)
* [Wiki X86 instruction listing](https://en.wikipedia.org/wiki/X86_instruction_listings)

## Compile
* `--32` : If you try 32 bit assembly code in 64 bit computer, this flag is needed for compile. Without this, you may encouter an error such as
```
 Error: invalid instruction suffix for `push'
``` 
But you can meet another error during linking if standard library is being used in 64 bit system such as 
```
ld: i386 architecture of input file `cpuid2.o` is incompatible with i386:x86-64 output
```
This link error can be avoided by a flag `-m elf_i386`

## Instruction suffix

* `b` (byte), `w` (word), `l` (doubleword), `q` (quadword) : 1, 2, 4, and 8 bytes, respectively

## X86_64 registers

* `r8` to `r16` : extra general purpose
    * suffix
        * `d` : 32 bit double-word
        * `w` : 16 bit word
        * `b` : 8 bit byte
    * For instance, `r8d`

## Calling conventions

https://stackoverflow.com/questions/2535989/what-are-the-calling-conventions-for-unix-linux-system-calls-on-x86-64
* Note that in x86_64 system, many arguments of a function will use stack in memory in addition to register.
* `%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9`, and stack

# OpenMP
http://www2.phys.canterbury.ac.nz/dept/docs/manuals/unix/DEC_5.0a_Docs/HTML/ARH9VBTE/PPCHPXXX.HTM

* https://openmp.llvm.org/Reference.pdf
* https://gcc.gnu.org/projects/gomp/


# Optimization

http://hugi.scene.org/online/hugi23/nfoptimi.htm

# Good and fun exercise when you have time =)

* https://www.xorpd.net/
    * https://www.xorpd.net/pages/xchg_rax/snip_00.html
        * Summary: various ways of setting registers to zero
        * `xor      eax,eax`: set `eax` to zero. A recommended way to set a zero to the register. ( https://stackoverflow.com/questions/33666617/what-is-the-best-way-to-set-a-register-to-zero-in-x86-assembly-xor-mov-or-and/33668295#33668295 )
        * `lea      rbx,[0]`: set `rbx` to zero
        * `loop     $`: set `ecx` to zero
        * `mov      rdx,0`: set `rdx` to zero

        

# References

* [Princeton CS](https://www.cs.princeton.edu/courses/archive/spr11/cos217/lectures/) : Lec n13~16
* [RPI-Modern Binary Exploitation](http://security.cs.rpi.edu/courses/binexp-spring2015/)
* [http://www.agner.org/optimize/](http://www.agner.org/optimize/)
* [Nasm tutorial](https://www.tutorialspoint.com/assembly_programming/assembly_quick_guide.htm)
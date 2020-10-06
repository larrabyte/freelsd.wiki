_Note: Steps 1 and 2 were written with the assumption that the reader is running Arch Linux. See this [OSDev](https://wiki.osdev.org/GCC_Cross_Compiler#Installing_Dependencies) wiki page if you use another Linux distro._

## The Process
1. [Installing any prerequisite libraries.](#installing-prerequisite-libraries)
2. [Installing any prerequisite programs.](#installing-prerequisite-programs)
3. [Compiling and installing Binutils and GCC.](#compiling-and-installing-binutils-and-gcc)
4. [Cloning and compiling the repository!](#cloning-and-compiling-the-repository)

## Installing Prerequisite Libraries
You'll need these libraries to create a cross compiler:
* `sudo pacman -S base-devel` _Installs gcc, make, bison, texinfo and flex._
* `sudo pacman -S libmpc mpfr gmp` _Installs libmpc, mpfr and gmp._

## Installing Prerequisite Programs
This wiki will use QEMU as the emulator, you can use whatever you wish as long as it supports emulating long mode.
* `sudo pacman -S qemu qemu-arch-extra` (installs QEMU and adds support for extra architectures)
* `sudo pacman -S nasm` (nasm > gas)

## Compiling and Installing Binutils and GCC
The latest version that I've tested is currently GCC 10.2.0 with Binutils 2.35. Download and extract the latest source code using the FTP mirrors below and extract their contents. You won't need the archives after this step, so I'll just delete them as soon as extraction is complete.
* `wget "http://ftpmirror.gnu.org/binutils/binutils-2.35.tar.gz"`
* `wget "http://ftpmirror.gnu.org/gcc/gcc-10.2.0/gcc-10.2.0.tar.gz"`
* `tar -xzf binutils-2.35.tar.xz && rm binutils-2.35.tar.gz`
* `tar -xzf gcc-10.2.0.tar.xz && rm gcc-10.2.0.tar.gz`

Now we need to specify what architecture the cross compiler will target and where it will be installed.
* `export TARGET=x86_64-elf` or `export TARGET=i686-elf` if you wish to target 32-bit systems.
* `export PREFIX=$HOME/Compilers` or any other suitable location.

We also have to add our compiler to the PATH so we can access it: `export PATH="$PREFIX/bin:$PATH"`

#### Compiling Binutils
Now that we have the source code ready, create another folder called binbuild and cd into it. We'll use Binutil's configure script to generate a Makefile before compiling the software. The following steps should be done **inside the `binbuild` folder.**
* `../binutils-2.35/configure --target=$TARGET --prefix="$PREFIX" --with-sysroot --disable-nls --disable-werror`
* `make -j4 && make install` Replace 4 with the number of cores you have in your system.

#### Compiling GCC
_If you are compiling GCC to target 32-bit FreeLSD, ignore the steps concerning `libgcc`._

Compiling GCC to target 64-bit FreeLSD requires us to compile libgcc using -mcmodel=large and -mno-red-zone. To do so, we'll first need to add a multilib variant of libgcc without red zone support. CD into the GCC source folder and make a new file called `t-x86_64-elf` inside `gcc/config/i386`. This file should contain the following:
```
MULTILIB_OPTIONS += mno-red-zone
MULTILIB_DIRNAMES += no-red-zone
```
Now, we have to modify `gcc/config.gcc` to tell GCC that we wish to use this new version of libgcc. Search for the following text snippet in your text editor:
```
 x86_64-*-elf*)
 	tm_file="${tm_file} i386/unix.h i386/att.h dbxelf.h elfos.h newlib-stdint.h i386/i386elf.h i386/x86-64.h"
 	;;
```
Modify this to include the new configuration:
```
 x86_64-*-elf*)
	tmake_file="${tmake_file} i386/t-x86_64-elf"
 	tm_file="${tm_file} i386/unix.h i386/att.h dbxelf.h elfos.h newlib-stdint.h i386/i386elf.h i386/x86-64.h"
 	;;
```

And that's all we have to do on the source front. Make another folder in the same location where you made `binbuild` and call it `gccbuild`. These steps assume you are currently working inside the gccbuild folder.
* `../gcc-10.2.0/configure --target=$TARGET --disable-nls --enable-languages=c,c++ --without-headers --prefix=$PREFIX`
* `make all-gcc -j4` Replace 4 with the number of cores you have in your system.
* **If targeting 64-bit:** `make all-target-libgcc -j4 CFLAGS_FOR_TARGET="-g -O2 -mcmodel=large -mno-red-zone"`
* **If targeting 32-bit:** `make all-target-libgcc -j4`
* `make install-gcc && make install-target-libgcc`

And that's it! All that's left to do is to add the cross compiler's path into your own shell path. You should be able to do that via .bashrc or your shell's equivalent.
* `export PATH="<where your cross compiler is located>/bin:$PATH"`

## Cloning and Compiling the Repository
Now we have our cross compiler, all that's left is to clone and compile FreeLSD. If you haven't added your cross compiler to your PATH, you can manually specify it's location in the Makefile that comes with the repo. Simply modify `CPP` to point to your cross compiler.
* `git clone https://github.com/larrabyte/freelsd`
* `make` or `make bochs` or `make vmware` 👍 
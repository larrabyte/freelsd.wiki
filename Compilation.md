_Note: Steps 1 and 2 were written with the assumption that the reader is running Arch Linux. See this [OSDev](https://wiki.osdev.org/GCC_Cross_Compiler#Installing_Dependencies) wiki page if you use another Linux distro._

## The Process
1. Installing any prerequisite libraries.
2. Installing any prerequisite programs.
3. Compiling and installing Binutils and GCC.
4. Cloning and compiling the repository!

## Installing Prerequisite Libraries
These commands will install the required libraries to make a cross compiler.
* `sudo pacman -S base-devel` (installs gcc, make, bison, texinfo and flex)
* `sudo pacman -S libmpc mpfr gmp`

## Installing Prerequisite Programs
This wiki will use QEMU as the emulator, you can use whatever you wish as long as it supports emulating long mode.
* `sudo pacman -S qemu qemu-arch-extra` (installs QEMU and adds support for extra architectures)

## Compiling and Installing Binutils and GCC
Download and extract the latest source code for both tools by writing these commands into a terminal:
* `wget "http://ftpmirror.gnu.org/binutils/binutils-2.35.tar.xz"`
* `wget "http://ftpmirror.gnu.org/gcc/gcc-10.2.0/gcc-10.2.0.tar.gz"`
* `tar -xf binutils-2.35.tar.xz && rm binutils-2.35.tar.xz`
* `tar -xf gcc-10.2.0.tar.xz && rm gcc-10.2.0.tar.xz`
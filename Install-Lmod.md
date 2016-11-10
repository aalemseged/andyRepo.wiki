## Introduction

Here, we will see how to install Lmod (and Lua, on which it depends) on Linux, without requiring root permissions. In some cases it also requires standard environment modules (Tcl/C software package).

### Lua

Build and install Lua using the source tarball available in the Lmod SourceForge repository (http://sourceforge.net/projects/lmod/files/). This version is a lot easier to build, and already includes the required extra Lua modules. At the time of writing this relates to the lua-5.1.4.8.tar.gz tarball.

Step 1: Download and unpack lua-5.1.4.8.tar.gz.

Step 2: Configure the Lua build, provide a custom installation prefix (e.g. $HOME/lua) and specify to statically link libraries (i.e. libreadline and ncurses), to avoid problems when modules that provide these libraries are being loaded. Then build and install via make:

> ./configure --with-static=yes --prefix=$HOME/lua && make && make install

Step 3: Make sure the lua binary is available in your $PATH (only required when building Lmod, see below):

> export PATH=$HOME/lua/bin:$PATH

Optionally, check whether the lua binary indeed doesn’t link to any unexpected readline or ncurses libraries:

>$ ldd $HOME/lua/bin/lua
        
> linux-vdso.so.1 (0x00007fffad7ff000)
        
> libm.so.6 => /lib64/libm.so.6 (0x00007ff9914db000)
       
> libdl.so.2 => /lib64/libdl.so.2 (0x00007ff9912d7000)
        
> libc.so.6 => /lib64/libc.so.6 (0x00007ff990f2a000)
        
> /lib64/ld-linux-x86-64.so.2 (0x00007ff9917d9000)

### Tcl

Go to http://www.tcl.tk and download the latest Tcl sources. At the time of writing, the latest available Tcl version was 8.5.15, which can be downloaded from here. The remainder of these commands will assume Tcl v8.5.15 is being installed, you may need to adjust them accordingly. Note: Stick to Tcl v8.5.x, don’t consider using the more recent v8.6.x or higher, since the environment modules package is not compatible with those Tcl versions.

Unpack the Tcl source tarball:

   > tar xfvz tcl8.5.15-src.tar.gz

Pick a location where you will install Tcl. It should be a directory you have write permissions on. My suggestion would be to use something like $HOME/.local/Tcl.

Go to the unix subdirectory of the unpacked Tcl directory, and run the configure script using the --prefix option:

   > cd tcl8.5.15/unix
   
   > ./configure --prefix=$HOME/.local/Tcl

If you’re building Tcl and environment modules on Mac, you should run configure in the tcl8.5.15/macosx directory instead.

Next, build Tcl using the make command. If the system you are building on has multiple cores, running make in parallel will speed up the build. Just use the -j option, and pass it a degree of parallelism (just use the number of cores your system has available), e.g.:

   > make -j 4

The final step consists of installing Tcl to the directory specified in step 4. To do this, simply run:

   > make install

All done! Now you are ready to build the environment modules package, which requires Tcl.

### Set up your environment

Because we’ve installed Tcl in a non-default location, we need to make sure your environment is setup up correctly to use them.

To make a long story short, this is the commands we need to execute:

> export LD_LIBRARY_PATH=$HOME/.local/Tcl/lib:$LD_LIBRARY_PATH

**Tip**: Add these line in .bashrc file, that way they’ll be executed every time we log in. 

### Lmod

Step 1: Download and unpack the latest available Lmod version, Lmod-6.1.tar.bz2 at the time of writing.

> tar xfvj Lmod-6.1.tar.bz2 && cd Lmod-6.1

Step 2: Configure, build and install Lmod build, in a custom prefix:

> ./configure --prefix=$HOME && make install

Step 3: Update $PATH so lmod is available (put this in your .bashrc):

> export PATH=$HOME/lmod/6.1/libexec:$PATH

Optionally, give it a spin:

> $ lmod --version

Pick a location where you will install Tcl. It should be a directory you have write permissions on. My suggestion would be to use something like $HOME/.local/Tcl.

Go to the unix subdirectory of the unpacked Tcl directory, and run the configure script using the --prefix option:

cd tcl8.5.15/unix
./configure --prefix=$HOME/.local/Tcl

If you’re building Tcl and environment modules on Mac, you should run configure in the tcl8.5.15/macosx directory instead.

Next, build Tcl using the make command. If the system you are building on has multiple cores, running make in parallel will speed up the build. Just use the -j option, and pass it a degree of parallelism (just use the number of cores your system has available), e.g.:

Step 4: Define module function to use lmod (optional for use with EasyBuild):

> source $HOME/lmod/6.1/init/bash

> export LMOD_CMD=$HOME/lmod/6.1/libexec/lmod


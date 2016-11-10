### To troubleshoot the error occurred while installing Lmod follow the following steps.

> cd ~/Lmod-6.1

> PATH=$HOME/.local/Tcl/bin:$PATH ./configure --prefix=$HOME

> cd $HOME/.local/Tcl/bin

> ln -s tclsh8.5 tclsh

> sudo yum install rsync

> sudo yum install tcl

> cd ~/Lmod-6.1

> ./configure --prefix=$HOME && make install

**Note:** If this is fine you can continue to the rest of the installations ([click here](https://github.com/aalemseged/andyRepo/wiki/Install-Lmod)).
## How to install EasyBuild on centos

### Introduction

EasyBuild is a software build and installation framework that allows you to manage (scientific) software on High Performance Computing (HPC) systems in an efficient way. It is motivated by the need for a tool that combines the following features:

* a flexible framework for building/installing (scientific) software
* fully automates software builds
* divert from the standard configure / make / make install with custom procedures
* allows for easily reproducing previous builds
* keep the software build recipes/specifications simple and human-readable
* supports co-existence of versions/builds via dedicated installation prefix and module files
* enables sharing with the HPC community (win-win situation)
* automagic dependency resolution
* retain logs for traceability of the build processes

Some key features of EasyBuild:

* build & install (scientific) software fully autonomously
    * also interactive installers, code patching, generating module file, ...
* easily configurable: config file/environment/command line
    * including aspects like module naming scheme
* thorough logging and archiving (see Understanding EasyBuild logs)
    * entire build process is logged thoroughly, logs are stored in install directory;
    * easyconfig file used for build is archived (install directory + file/svn/git repo)
* automatic dependency resolution (see Enabling dependency resolution, –robot / -r and –robot-paths)
    * build entire software stack with a single command, using --robot
* building software in parallel
* robust and thoroughly tested code base, fully unit-tested before each release
* thriving, growing community

Take a look at our HUST‘14 workshop paper Modern Scientific Software Management Using EasyBuild and Lmod ([download PDF here](http://hpcugent.github.io/easybuild/files/hust14_paper.pdf)) and use that as a reference in case you present academic work mentioning EasyBuild.

### Requirements

STEP 0: check EasyBuild requirements -- http://easybuild.readthedocs.io/en/latest/Installation.html
requirements 
- Python version 2.x -- https://www.python.org/ 
  (EasyBuild does not support Python3yet) 
    * To see how to install python [click here](https://github.com/aalemseged/andyRepo/wiki/Install-Python-2.x.x) 
- setuptools (recommended) -- https://pypi.python.org/pypi/setuptools
  (the bootstrap script will try to install an old setuptools version if it is missing)
    * To see how to install setuptools [click here](https://github.com/aalemseged/andyRepo/wiki/Install-Setuptools)
- an environment modules tool, providing the 'module' command; 
  Lmod is recommended, see https://github.com/TACC/Lmod 
    * To see how to install environment modules tool [click here](https://github.com/aalemseged/andyRepo/wiki/Install-Lmod) 
- either $LMOD_CMD must be defined, or the module command binary ('lmod') must be available via $PATH

### Final Output

$ python -V 

* Python 2.7.10

$ python -c "import setuptools; print setuptools.__version__" 

* 1.1.6

$ module --version

* Modules based on Lua: Version 6.4.1  2016-06-04 08:48 
* by Robert McLay mclay@tacc.utexas.edu

$ which lmod || echo "'lmod' not found"

* /Users/kehoste/.lmod/lmod/6.4.1/libexec/lmod

$ echo $LMOD_CMD

* /Users/kehoste/.lmod/lmod/6.4.1/libexec/lmod

### EasyBuild requirements OK!

**Next Step:** [Install Python](https://github.com/aalemseged/andyRepo/wiki/Install-Python-2.x.x) 
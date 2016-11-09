STEP 0: check EasyBuild requirements -- http://easybuild.readthedocs.io/en/latest/Installation.html
requirements 
- Python version 2.x -- https://www.python.org/ 
  (EasyBuild does not support Python3yet)  
- setuptools (recommended) -- https://pypi.python.org/pypi/setuptools
  (the bootstrap script will try to install an old setuptools version if it is missing)
- an environment modules tool, providing the 'module' command; 
  Lmod is recommended, see https://github.com/TACC/Lmod  
- either $LMOD_CMD must be defined, or the module command binary ('lmod') must be available via $PATH

## Final Output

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

# EasyBuild requirements OK!
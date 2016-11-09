STEP 0: check EasyBuild requirements -- http://easybuild.readthedocs.io/en/latest/Installation.html
requirements 
- Python version 2.x -- https://www.python.org/ 
  (EasyBuild does not support Python3yet)  
- setuptools (recommended) -- https://pypi.python.org/pypi/setuptools
  (the bootstrap script will try to install an old setuptools version if it is missing)
- an environment modules tool, providing the 'module' command; 
  Lmod is recommended, see https://github.com/TACC/Lmod  
- either $LMOD_CMD must be defined, or the module command binary ('lmod') must be available via $PATH
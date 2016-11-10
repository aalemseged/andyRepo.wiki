## Installation Instructions

The recommended way to bootstrap setuptools on any system is to download ez_setup.py and run it using the target Python environment. Different operating systems have different recommended techniques to accomplish this basic routine, so below are some examples to get you started.

* Setuptools requires Python 2.6 or later. 
* To install setuptools on Python 2.4 or Python 2.5, use the bootstrap script for setuptools 1.x.x.
* To install setuptools 28.8.0 on unix.

> Download [ez_setup.py](https://bootstrap.pypa.io/ez_setup.py) and run it using the target Python version. The script will download the appropriate version and install it for you:

Or you can use the below procedures

> wget https://bootstrap.pypa.io/ez_setup.py -O - | python

* Note that you will may need to invoke the command with superuser privileges to install to the system Python:

> wget https://bootstrap.pypa.io/ez_setup.py -O - | sudo python

* Alternatively, Setuptools may be installed to a user-local path:

> wget https://bootstrap.pypa.io/ez_setup.py -O - | python - --user

Note that on some older systems (noted on Debian 6 and CentOS 5 installations), wget may refuse to download ez_setup.py, complaining that the certificate common name *.c.ssl.fastly.net does not match the host name bootstrap.pypa.io. In addition, the ez_setup.py script may then encounter similar problems using wget internally to download setuptools-x.y.zip, complaining that the certificate common name of www.python.org does not match the host name pypi.python.org. Those are known issues, related to a bug in the older versions of wget (see Issue 59). If you happen to encounter them, install Setuptools as follows:

> wget --no-check-certificate https://bootstrap.pypa.io/ez_setup.py
> python ez_setup.py --insecure

**Next:** [https://github.com/aalemseged/andyRepo/wiki/Install-Setuptools](https://github.com/aalemseged/andyRepo/wiki/Install-Lmod)

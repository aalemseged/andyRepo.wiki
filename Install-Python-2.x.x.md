Step 1: Install GCC

Firstly make sure that you have gcc package installed on your system. Use following command to install gcc if you don’t have it installed.

 > sudo yum install gcc

If Debian/Ubuntu:

 > sudo apt-get install gcc

Step 2: Download Python 2.7

Download Python using following command from python official site. You can also download latest version in place of specified below.

 > cd /usr/src 

 > sudo wget https://www.python.org/ftp/python/2.7.12/Python-2.7.12.tgz

Step 3: Extract Archive and Compile

Use below set of commands to extract Python source code and compile it on your system using altinstall.

 > sudo tar xzf Python-2.7.12.tgz
   
 > cd Python-2.7.12
   
 > ./configure
   
 > make altinstall

make altinstall is used to prevent replacing the default python binary file /usr/bin/python.

Step 4: Check the Python Version

Check the latest version installed of python using below command

 > $ python2.7 -V
 
 > Python 2.7.12

**Next Step:** [Install Setuptools](https://github.com/aalemseged/andyRepo/wiki/Install-Setuptools)

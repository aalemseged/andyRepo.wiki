## Installing EasyBuild

Install EasyBuild using the bootstrap script (highly recommended):

> $ curl -O https://raw.githubusercontent.com/hpcugent/easybuild-framework/develop/easybuild/scripts/bootstrap_eb.py

> $ python bootstrap eb.py /tmp/$USER  # replace with your prefix!

> $ module use /tmp/$USER/modules/all

> $ module load EasyBuild

**Tip:** Include the last two commands in .bashrc file, so we don't need to use and load the modules every time we open a new shell or reboot our machine.

Update EasyBuild with . . . EasyBuild!

> $ eb EasyBuild-2.9.0.eb

or (requires EasyBuild 2.9.0):

> $ eb --install-latest-eb-release

Reference:

http://easybuild.readthedocs.org/en/latest/Installation.html

## Configuring EasyBuild

By default, EasyBuild will (ab)use $HOME/.local/easybuild .

You should configure EasyBuild to your preferences, via:

* configuration file(s): key-value lines, text files (e.g., prefix=/tmp )
* environment variables (e.g., $EASYBUILD PREFIX set to /tmp )
* command line parameters (e.g., --prefix=/tmp )

Consistency across these options is guaranteed (see eb --help | tail ).

Priority among different options: cmdline, env vars, config file.

For example:

* --prefix overrules $EASYBUILD PREFIX
* $EASYBUILD PREFIX overrules prefix in configuration file

Use eb --show-config to get an overview of the current configuration.

### Reference:

http://easybuild.readthedocs.org/en/latest/Configuration.html

## Basic usage

* specify software name/version and toolchain to ‘eb’ command
* commonly via name(s) of easyconfig file(s):

    > eb GCC-4.9.2.eb Clang-3.6.0-GCC-4.9.2.eb

* or directory name(s) providing set(s) of easyconfig files:

    > eb $HOME/myeasyconfigs

* or via command line options:

    > eb --software-name=GCC

* --robot/-r: dependency resolution, --debug/-d: debug logging

    > eb WRF-3.6.1-foss-2015a-dmpar.eb -dr

* Obtain easyconfigs from specified PR (type <type 'int'>)

    > --from-pr=PR#

### Reference:

http://easybuild.readthedocs.org/en/latest/Using_the_EasyBuild_command_line.html
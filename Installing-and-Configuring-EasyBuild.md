## Installing EasyBuild

Install EasyBuild using the bootstrap script (highly recommended):

> $ curl -O https://raw.githubusercontent.com/hpcugent/easybuild-framework/develop/easybuild/scripts/bootstrap_eb.py

> $ python bootstrap eb.py /tmp/$USER  # replace with your prefix!

> $ module use /tmp/$USER/modules/all

> $ module load EasyBuild

Update EasyBuild with . . . EasyBuild!

> $ eb EasyBuild-2.9.0.eb

or (requires EasyBuild 2.9.0):

> $ eb --install-latest-eb-release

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
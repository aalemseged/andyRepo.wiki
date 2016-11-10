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
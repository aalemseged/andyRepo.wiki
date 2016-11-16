* Now that you have configured everything, use the display command to see what
r10k would do for you:

 _[vagrant@puppetmaster environments]$_ **r10k deploy display -v**

**example** (/etc/puppetlabs/code/environments)

- test

**modules:**

- inifile

- stdlib

- mcollective

- systemstd

- strings

- production

**modules:**

- inifile

- stdlib

- mcollective

- systemstd

- strings

That looks exactly like what we have configured. Now you can either move to another
server that doesn’t have this environment data, or you can move it aside:

 _[vagrant@client ~]$_ **cd /etc/puppetlabs/code**

 _[vagrant@client code]$_ **mv environments environments.backup**

Now redeploy your environments using r10k, as shown here:

 _[vagrant@client ~]$_ **r10k deploy environment -p -v**

_Deploying environment /etc/puppetlabs/code/environments/test_

_Deploying module /etc/puppetlabs/code/environments/test/modules/inifile_

_Deploying module /etc/puppetlabs/code/environments/test/modules/stdlib_

_Deploying module /etc/puppetlabs/code/environments/test/modules/mcollective_

_Deploying module /etc/puppetlabs/code/environments/test/modules/systemstd_

_Deploying module /etc/puppetlabs/code/environments/test/modules/strings_

_Deploying environment /etc/puppetlabs/code/environments/production_

_Deploying module /etc/puppetlabs/code/environments/production/modules/inifile_

_Deploying module /etc/puppetlabs/code/environments/production/modules/stdlib_

_Deploying module /etc/puppetlabs/code/environments/production/modules/mcollective_

_Deploying module /etc/puppetlabs/code/environments/production/modules/systemstd_

_Deploying module /etc/puppetlabs/code/environments/production/modules/strings_

* It’s that easy to deploy your environments on a Puppet server or on a Vagrant instance for testing purposes.
 Anyone with acces control repo can re-create the known state of every environment in a minute. You can use this approach for building new Puppet servers, staging infrastructure, or development setups on your
laptop. Seriously, it doesn’t get easier than this.

* When a module is added or upgraded, the changes can be tested in one environment
and then merged from the development branch to production.

Next [Updating a Single Environment](https://github.com/aalemseged/andyRepo/wiki/Updating-a-Single-Environment)
* You’ll need to create an r10k configuration file at /etc/puppetlabs/r10k/r10.yaml. You
can install one from the learning repository we’ve been using with this command:
   
      **$ mkdir /etc/puppetlabs/r10k**
      
      **$ cp /vagrant/etc-puppet/r10k.yaml /etc/puppetlabs/r10k/**

* Edit the file to list your control repository as a source. The file should look like this:

 The location to use for storing cached Git repos
 
 **cachedir:** '/var/cache/r10k'
 
 A list of repositories to create

 **sources:**
 
 Clone the Git repository and instantiate an environment per branch
example:

**basedir:** '/etc/puppetlabs/code/environments'

**remote: 'git@github.com:jorhett/learning-mcollective'**
 
 **prefix:** false

 An optional command to be run after deployment

 **postrun:** ['/path/to/command','--opt1','arg1','arg2']

* You can list multiple sources for teams with their own control repositories. Enable the
prefix option if the same branch name exists in multiple sources. As almost every
control repo has the production branch, this will almost always be necessary:

**sources:**

 **storefront:**

 **basedir:** _'/etc/puppetlabs/code/environments'_
 
 **remote:** _'git@github.com:example/storefront-control'_
 
**prefix:** _true_

**warehouse:**

**basedir:** _'/etc/puppetlabs/code/environments'_

**remote:** _'git@github.com:example/warehouse-control'_

 **prefix:** _true_

Next [Adding New Environments](https://github.com/aalemseged/andyRepo/wiki/Adding-New-Environments)

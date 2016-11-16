* To check out or update the files in an environment (environment.conf, Puppetfile,
modules, etc.), use this command:
 
   _[vagrant@puppetmaster ~]$_ **r10k deploy environment test -v**

* To update the modules specified by an environment’s Puppetfile, use this command:

    _[vagrant@puppetmaster ~]$_ **r10k deploy environment test --puppetfile -v**

* You can update a specific module in all environments, or just one environment:
 
   _[vagrant@puppetmaster ~]$_ **r10k deploy module stdlib -v**

   _[vagrant@puppetmaster ~]$_ **r10k deploy module -e test mcollective -v**

**Note:** r10k operates silently unless you supply the -v verbose option.
The purge command will silently remove modules that aren’t listed in the Puppetfile. Always use -v or --verbose when performing destructive operations.

* When you are comfortable using r10k, you may wish to utilize r10k commands within Git post-commit hooks, in Jenkins jobs, or through MCollective to automatically push out changes to environments.
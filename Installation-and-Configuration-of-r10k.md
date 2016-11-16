## Managing Environments with r10k

* Environments provide a useful separation that allows independent development of
new features and bug fixes. However, it does enable a diverse structure of many mod‐
ules in multiple states of development. Tracking dependencies would be a nightmare
without a tool to manage this. r10k provides a way to track and manage dependencies
that snaps right into a branch-oriented workflow.
  
   * Puppet Enterprise includes r10k in the [Code Manager](https://docs.puppet.com/pe/latest/code_mgr.html) 
installation, which makes the following step unnecessary.
* Create a cache directory for r10k and make it writable by the vagrant user before
installing the r10k gem:

**_sudo mkdir /var/cache/r10k_**

**_sudo chown vagrant /var/cache/r10k_**

**_$ sudo gem install r10k_**

_Fetching: r10k-2.2.0.gem (100%)_

_Successfully installed r10k-2.2.0_

_Parsing documentation for r10k-2.2.0_

_Installing ri documentation for r10k-2.2.0_

_1 gem installed_
   
[Listing Modules in the Puppetfile](https://github.com/aalemseged/andyRepo/wiki/Listing-Modules-in-the-Puppetfile)
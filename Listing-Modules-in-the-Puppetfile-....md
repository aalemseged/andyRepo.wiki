* As you can see, this format lets you control the source and the version on a module-
by-module basis. Development environments might track the master branch to get
the latest module updates, whereas production environments can lock in to release
versions. This allows each environment individual levels of specification and control.
You can validate the Puppetfile syntax using the puppetfile check command. This
only works when you are in the environment directory containing the Puppetfile and
modules/ subdirectory:
 
   _[vagrant@client ~]$ cd_ **/etc/puppetlabs/code/environments/test**
 
   _[vagrant@client test]$_ **r10k puppetfile check**

   _Syntax OK_

* r10k can remove any module not specified in the Puppetfile. This can be especially
useful after a major update has been merged, where some modules are no longer necessary:
 
 _[vagrant@client ~]$_ cd **/etc/puppetlabs/code/environments/test**

 _[vagrant@client test]$_ **r10k puppetfile purge -v**

 _INFO -> Removing unmanaged path_

 /etc/puppetlabs/code/environments/test/modules/now-obsolete

**Note:** The purge command will silently wipe out any module that you forgot to add to the Puppetfile. 
Always use -v or --verbose when performing a purge.

* To prevent r10k from wiping out a module you are building, you can add an entry to
the Puppetfile that tells r10k to ignore it:

  __still hacking on this__
 
  _**mod** 'my-test', :local => true_


**Next** [Creating a control repository](https://github.com/aalemseged/andyRepo/wiki/Creating-a-Control-Repository-%28in-r10k%29)


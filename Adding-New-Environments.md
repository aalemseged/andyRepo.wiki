* Create a branch of this repository for each environment in the $codedir/environments
directory, as shown here:

 _[vagrant@client~]$_ **cd /etc/puppetlabs/code/environments**

 _[vagrant@client environments]$_ **git clone production test**

 _[vagrant@client production]$_ **cd test**
 
 _[vagrant@client test]$_ **git checkout -b test**

* If the environment directory already exists inside the specified basedir , the clone
command will fail. You may want to rename the existing environment directory, then
move the files to the newly created repository:

 _[vagrant@client_  production]$ **mv test test.backup**

 _[vagrant@client_ environments]$ **git clone production test**

 _[vagrant@client_ production]$ **cd test**

 _[vagrant@client_ test]$ **git checkout -b test**

 _[vagrant@client_ test]$ **mv ../test.backup/* ./**
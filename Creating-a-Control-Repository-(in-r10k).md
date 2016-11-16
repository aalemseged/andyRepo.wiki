* Create a new repository to contain a map of environments in use. This is called a
control repository.

**Note:** if you are unsure of how or where to place a control repository,follow the instructions in this link
 [publishing-a-module-on-github](https://trello-attachments.s3.amazonaws.com/5818744f9e9665b989cabdd7/581b9bcd67ffed24c6cc47f7/3913e4863cdd3ebc0177164b96a99cc0/Learning_Puppet_4.pdf) on page 285 to create a new GitHub repository.

* Add the following files from your production environment:

     * environment.conf
     * A Puppetfile
     * The manifests/ directory and everything in it
     * The hieradata/ directory (optional)

* If you want to import from your existing setup, the process could look something like
this:
**Note:** Don’t forget to change the branch name as the first step. This
will avoid creating a master branch that you need to remove.

_[vagrant@client ~]$_ **cd /etc/puppetlabs/code/environments/production**

_[vagrant@client production]$_ **git init**

_[vagrant@client production]$_ **git checkout -b production**

Switched to a new branch 'production'

_[vagrant@client production]$_ **git add environment.conf**

_[vagrant@client production]$_ **git add Puppetfile**

_[vagrant@client production]$_ **git add manifests**

_[vagrant@client production]$_ **git commit -m "production environment"**

[production (root-commit) 7204191] production environment

3 files changed, 71 insertions(+)

create mode 100644 environment.conf

_[vagrant@client production]$_ **git remote add origin \**

**https://github.com/example/control-repo.git**

_[vagrant@client production]$_ **git push --set-upstream origin production**

Counting objects: 3, done.

Compressing objects: 100% (2/2), done.

Writing objects: 100% (3/3), 657 bytes | 0 bytes/s, done.

Total 3 (delta 0), reused 0 (delta 0)

To https://github.com/jorhett/control-repo-test.git

 _[new branch]_

production -> production

Branch production set up to track remote branch production from origin.

**Note:** Don’t forget to change the branch name as the first step. This
will avoid creating a master branch that you need to remove.

* If you want to start from an existing example, [clone the puppet labs control repository template](https://github.com/puppetlabs/control-repo).

**Next:** [Configuring a Resources(in r10k)](https://github.com/aalemseged/andyRepo/wiki/Configuring-r10k-Sources)


* Create a new repository to contain a map of environments in use. This is called a
control repository.

**Note:** if you are unsure of how or where to place a control repository,follow the instructions in this link
 [publishing-a-module-on-github](https://trello-attachments.s3.amazonaws.com/5818744f9e9665b989cabdd7/581b9bcd67ffed24c6cc47f7/3913e4863cdd3ebc0177164b96a99cc0/Learning_Puppet_4.pdf) on page 285 to create a new GitHub repository.

* Add the following files from your production environment:

     * environment.conf
     * A Puppetfile
     * The manifests/ directory and everything in it
     * The hieradata/ directory (optional)
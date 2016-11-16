## Managing Environments with r10k

Environments provide a useful separation that allows independent development of
new features and bug fixes. However, it does enable a diverse structure of many mod‐
ules in multiple states of development. Tracking dependencies would be a nightmare
without a tool to manage this. r10k provides a way to track and manage dependencies
that snaps right into a branch-oriented workflow.
  
   Puppet Enterprise includes r10k in the Code Manager[Code Manager](https://docs.puppet.com/pe/latest/code_mgr.html) installa‐
tion, which makes the following step unnecessary.